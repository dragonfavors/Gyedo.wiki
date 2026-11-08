# Screen과 비동기 생명주기

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

**상태 변경 → 비동기 훅 대기 → 완료 이벤트 → 호출한 Task 완료** 순서입니다.

`OnActivatedAsync()` 안에서는 이미 `IsActive == true`입니다. 다만 활성화 처리가 끝났는지는 `await ActivateAsync()`로 확인합니다. 화면 VM은 `Screen`을 상속하고 필요한 비동기 훅을 재정의합니다.

| 동작 | 완료까지의 순서 |
|---|---|
| 생성 | `Deactivated`, 초기화는 아직 하지 않음 |
| `ActivateAsync(token)` | `Active`·메시지 구독 → 필요 시 `OnInitialActivatedAsync(token)` → `OnActivatedAsync(token)` → `Activated` |
| `DeactivateAsync()` | 활성화 취소·대기 → `Deactivated`·메시지 구독 해제 → `OnDeactivatedAsync()` → `Deactivated` 이벤트 |
| `CloseAsync()` | 활성화 취소 → 필요 시 비활성화 → View 해제 → `Closed` → `OnClosedAsync()` → `Closed` 이벤트 |
| 닫힌 화면 다시 활성화 | 초기화부터 다시 실행. 이미 폐기한 객체는 재사용하지 않음 |

일반적인 닫기 요청은 `await RequestCloseAsync()`입니다. 부모가 `CanCloseAsync()`를 확인해 거절하면 `false`, 종료·부모 정리까지 끝나면 `true`를 반환합니다. **닫기와 객체 폐기는 별개**이며, Conductor는 설정에 따라 자식 종료 후 폐기까지 기다립니다.

`OnStateChangedAsync(previous, current)`는 상태 변경 직후, `StateChanged`는 주 수명주기 훅과 완료 이벤트 이후 호출합니다. 완료된 상태로 다시 전환하면 훅을 반복하지 않지만 실패한 정리는 재시도합니다. 닫힌 화면에 `DeactivateAsync()`를 호출해도 다시 활성화하지 않습니다.

## ObservableRecipient 연결

`Screen`은 `ValidatingModelBase`를 통해 Toolkit의 실제 `ObservableRecipient`를 상속합니다. `IRecipient<TMessage>` 구현은 활성화 때 자동 등록되고 비활성화 때 해제됩니다. 기본 전달자는 `WeakReferenceMessenger.Default`이며, Screen을 직접 상속한 VM은 `base(validator, messenger)`로 전달자를 지정할 수 있습니다. `IsActive`는 읽기 전용으로 노출하고 비동기 전환 메서드에서만 변경합니다. Toolkit의 동기 콜백은 구독 연결을 담당하며 앱은 비동기 훅을 재정의합니다.

`OnInitialActivatedAsync`·`OnActivatedAsync`에서는 IsActive가 true이고, `OnDeactivatedAsync`에서는 false입니다. `OnClosedAsync`에서는 ScreenState가 Closed입니다. **상태와 작업 완료는 다릅니다. 완료는 반환 Task 또는 완료 이벤트로 확인합니다.**

수신 기간은 `Messenger`(활성화~비활성화), `LongMessenger`(최초 활성화 시작~닫기), `AlwaysMessenger`(생성된 인스턴스가 살아 있는 동안) 중에서 선택합니다. LongMessenger는 초기화 훅 전에 등록하고 종료 훅 전에 해제하며, 비활성화·초기화 실패에서는 유지합니다. AlwaysMessenger는 닫힌 뒤에도 인스턴스가 살아 있으면 수신합니다. 두 메신저는 별도의 공유 약한 참조 메신저입니다. [사용 예제](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Messaging#수신-기간-선택)를 참고하세요.

## 비동기 훅 작성

```csharp
using Stylet;
using System;
using System.Threading;
using System.Threading.Tasks;

public class ContentViewModel : Screen
{
    private readonly Func<CancellationToken, Task<string>> load;
    private string content = "";
    public string Content
    {
        get => this.content;
        private set => this.SetProperty(ref this.content, value);
    }

    public ContentViewModel(Func<CancellationToken, Task<string>> load) => this.load = load;

    protected override async Task OnActivatedAsync(CancellationToken cancellationToken)
    {
        string result = await this.load(cancellationToken);
        cancellationToken.ThrowIfCancellationRequested();
        this.Content = result;
    }
}
```

초기화는 성공할 때까지 다음 활성화에서 다시 시도합니다. 한 번 성공하면 닫았다 다시 열 때까지 유지됩니다. 활성화마다 갱신할 내용은 `OnActivatedAsync`에 둡니다. 생성자에서 비동기 화면 전환을 시작하지 말고 `OnInitialActivatedAsync`로 옮깁니다.

Conductor 파생 클래스에서 훅을 재정의하면 `await base.OnActivatedAsync(token)`, `await base.OnDeactivatedAsync()`, `await base.OnClosedAsync()`를 호출해 자식 처리를 유지합니다.

## 닫기 요청과 종료 확인

일반 VM에서는 `await RequestCloseAsync(result)`를 사용합니다. 부모가 `CanCloseAsync()`를 확인해 거절하면 `false`, 종료와 부모의 정리가 끝나면 `true`를 반환합니다. 부모가 없으면 예외가 발생합니다.

```csharp
public override async Task<bool> CanCloseAsync()
{
    if (this.HasUnsavedChanges)
        return false; // 앱의 확인 대화상자 등으로 교체
    return await base.CanCloseAsync();
}
```

Conductor의 `base.CanCloseAsync()`는 자식 조건도 확인합니다. 종료 조건 확인 단계에서는 취소·폐기를 수행하지 않습니다. 여러 자식 중 하나라도 거절하면 전체 종료를 중단합니다.

직접 호출하는 `CloseAsync()`와 `ScreenExtensions.TryCloseAsync()`는 종료 확인을 우회하는 하위 API입니다. 종료를 허용할지 묻는 앱 동작에는 `RequestCloseAsync` 또는 `CloseItemAsync`를 사용하세요.

## 취소·오류·재진입

- 비활성화·종료 요청은 진행 중인 활성화에 취소를 먼저 전달합니다. 자식 로딩 중 종료 요청도 종료 허용 후 로딩을 먼저 취소합니다.
- 취소 토큰을 서비스에 전달하고 결과 반영 직전에도 확인하세요. 취소를 무시하는 작업이 끝나지 않으면 전환·종료도 기다립니다.
- 활성화 실패·취소는 `Deactivated`로 되돌리고 메시지 구독을 해제한 뒤 `OnDeactivatedAsync()`로 정리합니다. `Activated` 완료 이벤트 없이 호출자에게 오류를 전달합니다.
- 비활성화·종료 훅 실패 시 이미 바뀐 상태를 유지하며 완료 이벤트는 보내지 않습니다. 같은 메서드로 실패한 정리를 재시도합니다. 종료 정리 실패 후에는 CloseAsync를 성공시킨 뒤 다시 활성화합니다. 이미 끝난 자식 정리는 되돌리지 않습니다.
- 같은 화면의 수명주기와 같은 Conductor의 탐색은 호출 순서대로 실행합니다. 훅 안에서 자기 전환이나 현재 부모의 탐색을 다시 기다리는 재진입은 예외로 알립니다.
- 호출한 전환 메서드의 Task가 완료·오류·취소를 전달합니다.

## View 로딩과 UI 스레드

`OnViewLoadedAsync()`는 `IViewLifecycleAware.ViewLoadedAsync()`에서 호출합니다. 같은 화면의 수명주기 작업과 순차 실행하며 실제 View의 Loaded 이벤트에 대응합니다. 창은 활성화 완료 후 표시하므로 활성화 훅에서 View의 Loaded를 기다리지 않습니다.

코어는 View를 보관하지 않습니다. WPF ViewManager는 `OnClosedAsync` 호출 전에 `ViewReleaseRequested`에서 캐시를 해제합니다. `Closed` 이벤트에서 새 View를 연결할 수 있습니다.

상태 변경은 UI 스레드에서 순서대로 호출합니다. 훅을 자동으로 `Task.Run`에 옮기지 않습니다. CPU 작업과 UI 반영은 앱에서 분리하고, 속성 알림에는 기존 `PropertyChangedDispatcher`가 적용됩니다. 이벤트는 완료 알림이며 비동기 수명주기 작업은 훅에 둡니다.

## 종료와 폐기

Conductor는 자식 종료를 기다린 뒤 부모 연결을 해제합니다. `DisposeChildren == true`이면 `IAsyncDisposable.DisposeAsync()`를 우선 기다리고, 없으면 `IDisposable.Dispose()`를 호출합니다. 루트 VM의 폐기는 DI 호스트가 담당하며 WindowManager가 임의로 Dispose하지 않습니다.

임의의 Toolkit 명령, 타이머, 메시지 구독은 자동으로 수명주기 Task에 포함되지 않습니다. 필요한 경우 활성화 토큰과 연결하고 `OnDeactivatedAsync`·`OnClosedAsync`에서 완료를 기다립니다. `Screen` 자체가 자동으로 모든 백그라운드 작업을 찾아 정리하지는 않습니다.

[화면 전환과 탭](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Conductors)
