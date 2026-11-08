# VM 사이의 메시징

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

Screen은 ObservableRecipient 기반이므로 Toolkit의 IMessenger와 IRecipient<T>도 사용할 수 있습니다. IRecipient 구현은 활성화 때 자동 등록되고 비활성화 때 해제됩니다. 아래 IEventAggregator는 별도의 기존 메시징 API이며 두 전달자는 메시지를 공유하지 않습니다.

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

현재 기본 메시징은 Stylet의 EventAggregator입니다. Toolkit의 IMessenger와 자동 연결되지 않으며, ObservableRecipient의 활성 상태와 Screen.IsActive도 자동 연동하지 않습니다.

[RedditBrowser 메시징 예](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.RedditBrowser/Pages/ShellViewModel.cs) · [화면 생명주기](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens)
