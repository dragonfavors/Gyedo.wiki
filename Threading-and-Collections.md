# UI 스레드와 컬렉션

[문서 홈](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

**비동기는 백그라운드 실행을 뜻하지 않습니다.** 화면 전환과 UI 상태 변경은 UI 스레드에서 호출하고, I/O 대기는 await합니다. 무거운 계산은 필요에 따라 별도 작업으로 분리합니다.

## Dispatcher 사용

WPF 초기화가 Execute.Dispatcher를 연결합니다. 연결 전 기본값은 호출 스레드에서 동기 실행입니다.

| API | 동작 |
|---|---|
| OnUIThread(Action) | UI이면 즉시 실행, 아니면 게시 |
| OnUIThreadAsync(Action) | 위 동작의 완료를 Task로 제공 |
| PostToUIThread(Action) | UI에서도 항상 게시 |
| PostToUIThreadAsync(Action) | 항상 게시하고 완료를 기다릴 수 있음 |
| OnUIThreadSync(Action) | UI 실행이 끝날 때까지 호출 스레드를 대기 |

비동기 메서드 안에서 조회와 화면 갱신을 분리합니다. 아래 Rows는 앱의 BindableCollection입니다.

```csharp
var rows = await repository.LoadAsync(cancellationToken);
await Execute.OnUIThreadAsync(() =>
{
    this.Rows.Clear();
    this.Rows.AddRange(rows);
});
```

입력은 Action입니다. **async 람다를 넘기면 async void가 되어 내부 작업 완료를 기다리지 못합니다.** UI 스레드에서 `.Wait()`·`.Result`로 Task를 막는 것도 피합니다.

## 속성 알림

VM에서 `this.PropertyChangedDispatcher = Execute.OnUIThread;`로 PropertyChanged·ErrorsChanged 전달을 UI로 보낼 수 있습니다. 기본값은 즉시 동기 실행입니다.

이는 알림만 옮깁니다. 필드 변경, PropertyChanging, 생성 콜백, 명령 상태 알림까지 함께 이동하지는 않습니다. 가능한 한 UI 변경 작업 전체를 UI 스레드에서 실행하세요.

## BindableCollection

```csharp
using Stylet;

var rows = new BindableCollection<string>();
rows.AddRange(new[] { "첫 번째", "두 번째" });
rows.RemoveRange(new[] { "첫 번째" });
rows.Refresh();
```

범위 변경은 Reset 알림을 보내므로 UI가 목록 전체를 갱신할 수 있습니다. 컬렉션 변경에는 Execute의 동기 UI 전달을 사용하지만, 동시에 읽고 쓰는 용도의 컬렉션은 아닙니다.

**Conductor.Items는 읽기 전용 화면 목록**입니다. 이 예제의 데이터 컬렉션과 달리 AddItemAsync·ActivateItemAsync·CloseItemAsync·ClearAsync로 변경합니다. [탐색](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Conductors)
