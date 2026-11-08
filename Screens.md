# Screen과 VM 생명주기

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

화면 VM은 `Screen`을 상속합니다. 일반 데이터 모델은 Toolkit의 `ObservableObject`만 사용해도 되며, 그 경우 화면 생명주기는 없습니다.

## 상태와 훅

| 시점 | 상태 / 호출 |
|---|---|
| 생성 | `Deactivated`, `IsActive == false` |
| 최초 활성화 | `Active` → `OnInitialActivate()` → `OnActivate()` |
| 비활성화 | `Deactivated` → `OnDeactivate()` |
| 다시 활성화 | `Active` → `OnActivate()` |
| 종료 확정 | 필요 시 비활성화 → View 해제 요청 → `Closed` → `OnClose()` |

`OnStateChanged(previous, current)`는 상태가 바뀔 때 해당 활성화·비활성화·종료 훅보다 먼저 호출됩니다. `Activated`, `Deactivated`, `Closed`, `StateChanged` 이벤트도 제공합니다.

같은 상태로 전환하면 상태 훅은 반복 실행하지 않습니다. 닫힌 VM을 다시 활성화하면 초기 활성화 표시가 초기화되어 `OnInitialActivate`도 다시 실행됩니다. 이미 폐기한 VM이나 Scope의 객체는 재사용하지 않습니다.

Conductor나 WindowManager가 이 전환을 담당합니다. 화면을 닫을 때는 VM에서 `RequestClose()`를 호출합니다.

## 종료 허용 여부

```csharp
using Stylet;
using System.Threading.Tasks;
using System.Windows;

public class EditorViewModel : Screen
{
    private readonly IWindowManager windows;
    public bool HasUnsavedChanges { get; set; }

    public EditorViewModel(IWindowManager windows) => this.windows = windows;

    public override Task<bool> CanCloseAsync()
    {
        bool allowed = !this.HasUnsavedChanges ||
            this.windows.ShowMessageBox("변경 내용을 버리고 닫을까요?", "확인",
                MessageBoxButton.YesNo) == MessageBoxResult.Yes;
        return Task.FromResult(allowed);
    }
}
```

위 예제는 WPF 앱용입니다. 공통 VM을 만들 때는 확인 대화상자를 앱의 서비스 인터페이스로 분리하세요.

`RequestClose`는 부모에게 종료를 요청하며, 부모가 `CanCloseAsync`를 확인합니다. 부모가 없는 VM에서는 예외가 발생합니다. `(IScreenState)vm.Close()`와 `ScreenExtensions.TryClose(vm)`는 종료 확인을 우회하는 상태 전환 API입니다.

Conductor의 종료 조건을 추가할 때는 자식 검사도 유지합니다.

```csharp
public override async Task<bool> CanCloseAsync()
{
    return !this.IsSaving && await base.CanCloseAsync();
}
```

위 메서드는 `IsSaving` 속성을 가진 Conductor 파생 클래스에 작성하는 예입니다.

## View 로딩은 별개

`OnViewLoaded()`는 UI 어댑터의 `IViewLifecycleAware.ViewLoaded()` 알림으로 호출됩니다. VM 활성화와 호출 순서가 항상 같다고 가정하지 않습니다. View가 다시 로드되면 다시 호출될 수 있습니다.

코어 `Screen`은 실제 View를 보관하지 않습니다. WPF `ViewManager`가 연결과 재사용을 관리하며, 종료 시 `ViewReleaseRequested`로 이전 연결을 해제한 후 `OnClose`가 실행됩니다.

## 종료와 Dispose

- `Screen` 자체는 `IDisposable`을 구현하지 않습니다.
- Conductor는 `DisposeChildren == true`이고 자식이 `IDisposable`이면 폐기를 시도합니다.
- WindowManager는 창을 닫았다고 VM의 Dispose를 자동 호출하지 않습니다.
- DI가 소유한 VM은 [컨테이너/Scope의 소유권 규칙](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)을 따릅니다.
- 실행 중인 Task, 타이머, 메시지 구독은 자동으로 취소·해제되지 않습니다.

`OnActivate`, `OnDeactivate`, `OnClose`, `OnViewLoaded`는 현재 동기 훅입니다. `async void`로 바꿔도 프레임워크가 완료를 기다리지 않습니다. 종료 판단만 `CanCloseAsync`를 통해 기다릴 수 있습니다.

훅은 상태를 바꾸는 호출 흐름에서 실행됩니다. 상태 이벤트 전달에는 `Execute`를 사용하지만, 이것이 VM의 모든 동작을 자동으로 UI 스레드에 옮긴다는 뜻은 아닙니다.

Conductor의 훅을 재정의할 때는 `base.OnActivate()` 등도 호출해 자식 화면 처리를 유지하세요.

[다음: 화면 전환과 탭](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Conductors)
