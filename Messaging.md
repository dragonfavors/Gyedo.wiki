# VM 사이의 메시징

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

Screen은 ObservableRecipient 기반이며, `IRecipient<TMessage>`를 구현하면 수신 기간이 다른 세 메신저를 사용할 수 있습니다.

## 수신 기간 선택

| VM 상태 | `Messenger` | `LongMessenger` | `AlwaysMessenger` |
|---|---|---|---|
| 생성 직후, 아직 활성화하지 않음 | 수신 안 함 | 수신 안 함 | 수신 |
| 활성화 중 | 수신 | 수신 | 수신 |
| 활성화 후 비활성화됨 | 수신 안 함 | 수신 | 수신 |
| 닫힌 뒤에도 인스턴스를 보관 중 | 수신 안 함 | 수신 안 함 | 수신 |

```csharp
using CommunityToolkit.Mvvm.Messaging;
using Stylet;

public sealed record RefreshRequested;

public sealed class StatusViewModel : Screen, IRecipient<RefreshRequested>
{
    public void Receive(RefreshRequested message)
    {
        // 수신 처리
    }
}
```

발행하는 VM 안에서 목적에 맞는 메신저를 선택합니다.

```csharp
this.Messenger.Send(new RefreshRequested());
this.LongMessenger.Send(new RefreshRequested());
this.AlwaysMessenger.Send(new RefreshRequested());
```

각 호출은 해당 메신저의 구독자에게만 전달합니다. 세 메신저가 서로 메시지를 전달하는 것은 아닙니다. 모든 `IRecipient<T>` 구현이 자동 등록되므로 동일 타입을 다시 수동 등록할 필요는 없습니다.

- `Messenger`: Toolkit이 활성화 때 등록하고 비활성화 훅 전에 해제합니다.
- `LongMessenger`: `OnInitialActivatedAsync` 전에 등록하고 `OnClosedAsync` 전에 해제합니다. 초기화 실패·취소나 탭 비활성화에서는 유지합니다. 초기화 재시도·재활성화로 중복 등록하지 않으며, 닫았다 다시 열면 다시 등록합니다.
- `AlwaysMessenger`: Screen 생성자에서 등록합니다. 비활성화·닫기로 해제하지 않으므로 닫힌 VM도 참조가 남아 있으면 수신합니다. 앱이 직접 수신을 끝내려면 `AlwaysMessenger.UnregisterAll(this)`를 호출할 수 있습니다.

두 새 메신저는 모든 Screen이 공유하는 별도의 `WeakReferenceMessenger`입니다. 외부 참조가 사라진 VM을 메신저가 살려 두지 않습니다. 기존 생성자의 `messenger` 인자는 활성 상태용 `Messenger`만 지정합니다.

수신 코드는 발행한 스레드에서 실행됩니다. UI 갱신은 필요에 따라 Dispatcher로 전달합니다. `Send`는 수신자의 비동기 작업 완료를 기다리는 API가 아닙니다.

## 기존 EventAggregator

아래 `IEventAggregator`는 별도의 기존 메시징 API이며 Toolkit 메신저와 메시지를 공유하지 않습니다.

`IEventAggregator`로 서로 직접 참조하지 않는 VM 사이에 메시지를 전달할 수 있습니다. 기본 호스트가 Singleton으로 등록합니다.

## 구독과 수신

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using Stylet;
using System.Threading;
using System.Threading.Tasks;

public sealed record InventoryChanged(int Count);

public partial class InventoryViewModel : Screen, IHandle<InventoryChanged>
{
    private readonly IEventAggregator events;

    [ObservableProperty]
    private int count;

    public InventoryViewModel(IEventAggregator events) => this.events = events;

    protected override async Task OnActivatedAsync(CancellationToken cancellationToken)
    {
        await base.OnActivatedAsync(cancellationToken);
        this.events.Subscribe(this);
    }

    protected override async Task OnDeactivatedAsync()
    {
        this.events.Unsubscribe(this);
        await base.OnDeactivatedAsync();
    }

    public void Handle(InventoryChanged message) => this.Count = message.Count;
}
```

이 예제는 활성 화면만 메시지를 받습니다. 비활성 탭에서도 받아야 한다면 구독을 유지하고 `OnClosedAsync` 등 실제 소유권 종료 시점에 해제합니다.

## 발행

IEventAggregator를 주입받은 클래스에서 호출합니다.

```csharp
events.Publish(new InventoryChanged(10));
events.PublishOnUIThread(new InventoryChanged(20));
```

- `Publish`: 호출한 스레드에서 동기 전달
- `PublishOnUIThread`: Execute를 통해 UI 스레드로 전달
- `PublishWithDispatcher`: 앱이 제공한 전달 방식 사용

UI 상태를 바꾸는 수신자가 있고 발행이 백그라운드에서 이루어진다면 `PublishOnUIThread`를 사용합니다. UI로 게시된 처리가 끝날 때까지 기다리는 Task를 반환하는 API는 아닙니다.

## 채널

```csharp
events.Subscribe(receiver, "inventory");
events.Publish(new InventoryChanged(30), "inventory");
events.Unsubscribe(receiver, "inventory");
```

`receiver`는 IHandle을 구현한 객체입니다. 채널을 생략하면 기본 채널을 사용합니다. 발행·구독의 채널 이름을 일치시켜야 합니다. Unsubscribe에서 채널을 생략하면 해당 객체의 모든 구독을 제거합니다.

## 수명과 동작 범위

약한 참조를 사용하므로 구독만으로 수신 객체를 영구 보관하지는 않습니다. 하지만 살아 있는 비활성 VM의 메시지 수신을 자동으로 멈추지는 않습니다. 구독 범위를 명시적으로 관리하세요.

처리기는 메시지의 기반 타입·인터페이스를 받을 수 있습니다. `Handle`은 void이며, 비동기 핸들러 완료를 발행자가 기다리는 구조는 아닙니다.

기존 EventAggregator는 호스트에 등록되어 있지만 Toolkit의 세 메신저와 메시지를 공유하지 않습니다. Screen의 활성 상태는 ObservableRecipient와 연동하며, EventAggregator의 구독은 위 예제처럼 별도로 관리합니다.

[RedditBrowser 메시징 예](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.RedditBrowser/Pages/ShellViewModel.cs) · [화면 생명주기](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens)
