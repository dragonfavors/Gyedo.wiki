# 메시징

[문서 홈](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

VM은 `IRecipient<TMessage>`로 수신 코드를 작성하고, **발신할 메신저로 수신 기간을 선택**합니다.

## 세 가지 수신 기간

| 메신저 | 수신 기간 |
|---|---|
| `Messenger` | 활성화 → 비활성화 |
| `LongMessenger` | 최초 활성화 시작 → 닫기. 비활성 탭에서도 수신 |
| `AlwaysMessenger` | 생성된 인스턴스가 살아 있는 동안. 닫힌 뒤에도 수신 |

세 메신저는 서로 독립적이며 메시지를 서로 전달하지 않습니다. 같은 수신 코드를 사용해도 한 메신저로 보낸 메시지는 그 메신저의 구독자에게만 전달됩니다.

## 발신과 수신 예제

```csharp
using CommunityToolkit.Mvvm.Messaging;
using Stylet;

public sealed record SettingsChanged(string Theme);

public class SettingsViewModel : Screen
{
    public void ChangeTheme(string theme)
    {
        // 한 번 열린 뒤 아직 닫히지 않은 VM에게 전달
        this.LongMessenger.Send(new SettingsChanged(theme));
    }
}

public class EditorViewModel : Screen, IRecipient<SettingsChanged>
{
    public void Receive(SettingsChanged message)
    {
        // message.Theme 반영
    }
}
```

활성 VM에만 보내려면 `this.Messenger.Send(...)`, 생성되어 살아 있는 VM 모두에게 보내려면 `this.AlwaysMessenger.Send(...)`로 바꿉니다. `IRecipient<T>`는 자동 등록되므로 같은 수신자를 다시 수동 등록하지 않습니다.

## 등록과 해제 시점

- `Messenger`: 활성 상태 설정 후 등록, 비활성화 훅 전에 해제합니다.
- `LongMessenger`: `OnInitialActivatedAsync` 전에 등록, `OnClosedAsync` 전에 해제합니다. 초기화 실패·취소와 비활성화에서는 유지합니다. 재시도·재활성화로 중복 등록하지 않고, 닫았다 다시 열면 다시 등록합니다.
- `AlwaysMessenger`: Screen 생성자에서 등록합니다. 닫힌 VM도 앱이 참조를 보관하면 수신합니다. 직접 끝내려면 `AlwaysMessenger.UnregisterAll(this)`를 호출합니다.

기본 메신저는 약한 참조를 사용하므로 구독만으로 VM을 살려 두지 않습니다. Long·Always는 모든 Screen이 공유하는 별도의 인스턴스입니다. Screen 직접 상속 VM의 `base(validator, messenger)`는 활성 상태용 Messenger만 교체합니다. 발신자와 수신자는 같은 인스턴스를 사용해야 합니다.

## 스레드와 메시지 타입

수신은 발신한 스레드에서 실행됩니다. UI 갱신은 필요한 경우 `Execute.OnUIThread`로 전달합니다. `Receive`는 void이며 `Send`가 수신자의 비동기 작업 완료까지 기다리지는 않습니다.

Toolkit은 메시지의 기반 타입 구독자에게 파생 메시지를 자동 전달하지 않습니다. 토큰 채널도 지원하지만 자동 등록은 기본 채널입니다. 특정 채널은 명시적으로 등록·해제해야 합니다.

## 기존 EventAggregator

`IEventAggregator`는 별도의 기존 API이며 호스트에 Singleton으로 등록됩니다. Toolkit 메신저와 메시지를 공유하지 않습니다.

| 기능 | 기존 API |
|---|---|
| 수신 | `IHandle<T>.Handle(T message)` |
| 구독·해제 | `Subscribe(receiver)` / `Unsubscribe(receiver)` |
| 발신 | `Publish(message)` |
| UI 발신 | `PublishOnUIThread(message)` |
| 채널 | 구독·발신에 같은 문자열 채널 지정 |

기존 API는 기반 타입·인터페이스 수신도 지원하며, 구독 기간은 앱에서 직접 관리합니다. Toolkit으로 옮길 때는 수신 기간, 타입 전달, UI 전달을 함께 맞춥니다.
