# UI 스레드와 컬렉션

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

코어의 `Execute`는 `IDispatcher`만 사용합니다. WPF Bootstrapper 또는 StartStyletAsync가 실제 UI Dispatcher를 연결합니다. 연결 전 기본값은 호출한 스레드에서 실행하는 SynchronousDispatcher입니다.

## 실행 방법

| 메서드 | 동작 |
|---|---|
| `OnUIThread(Action)` | UI 스레드이면 즉시, 아니면 게시 |
| `OnUIThreadAsync(Action)` | 같은 동작을 하고 완료를 Task로 제공 |
| `PostToUIThread(Action)` | UI 스레드에서도 항상 게시 |
| `PostToUIThreadAsync(Action)` | 항상 게시하고 완료를 Task로 제공 |
| `OnUIThreadSync(Action)` | UI 스레드에서 실행될 때까지 호출자를 대기 |

비동기 조회와 UI 갱신을 나누는 메서드 본문 예입니다.

```csharp
var rows = await repository.LoadAsync(cancellationToken);
await Execute.OnUIThreadAsync(() =>
{
    this.Items.Clear();
    this.Items.AddRange(rows);
});
```

이 API들의 입력은 Action입니다. `async` 람다를 넣으면 async void가 되어 내부 비동기 작업의 완료를 제대로 기다리지 못합니다. 비동기 작업은 밖에서 await하고 UI 변경은 동기 람다로 전달하세요.

UI 스레드에서 작업을 `.Wait()`/`.Result`로 막은 채, 그 작업이 다시 UI Dispatcher를 기다리게 하면 교착될 수 있습니다.

## 속성 알림 디스패처

Screen과 ValidatingModelBase의 `PropertyChangedDispatcher`는 PropertyChanged·ErrorsChanged 전달에 적용됩니다. 기본값은 생성 시점의 `Execute.DefaultPropertyChangedDispatcher`이며, 기본 설정은 즉시 동기 실행입니다.

```csharp
this.PropertyChangedDispatcher = Execute.OnUIThread;
```

위 설정은 알림을 옮길 뿐입니다. 필드 대입, PropertyChanging, Toolkit 변경 훅과 명령 상태 갱신까지 함께 옮기지는 않습니다. 가능한 한 UI 상태 변경 자체를 UI 스레드에서 수행합니다.

`LabelledValue<T>`와 ObservableObject를 직접 상속한 모델에는 Stylet의 개별 알림 디스패처가 없습니다.

## BindableCollection

ObservableCollection 기반으로 범위 추가·삭제와 갱신 알림을 제공합니다.

```csharp
using Stylet;

var items = new BindableCollection<string>();
items.AddRange(new[] { "첫 번째", "두 번째" });
items.RemoveRange(new[] { "첫 번째" });
items.Refresh();
```

범위 작업은 개별 항목 알림을 억제하고 Reset 알림을 보냅니다. 큰 목록에서는 UI가 전체 목록을 다시 표시할 수 있습니다.

컬렉션 변경은 Execute의 동기 UI 전달을 사용합니다. 백그라운드에서 자유롭게 읽고 써도 안전한 동시성 컬렉션은 아닙니다. 읽기·열거와 수정이 겹치지 않게 관리하고, UI 스레드에서 배치 갱신하는 방식을 권장합니다.

`Refresh()`는 컬렉션 바인딩 갱신용입니다. 제거된 PropertyChangedBase의 모델 Refresh와는 다릅니다.

[검증의 스레드 처리](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Validation) · [Toolkit 알림](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/MVVM-Toolkit)
