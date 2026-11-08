# 창과 대화상자

[문서 홈](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

`IWindowManager`를 주입받아 WPF 창을 표시합니다. View는 Window여야 하며 모든 표시 API를 await합니다.

## 무엇을 기다리는가

| API | Task 완료 시점 |
|---|---|
| `ShowWindowAsync(vm)` | VM 활성화와 창 표시 완료 |
| `ShowDialogAsync(vm)` | 활성화·표시 후 대화상자 종료. bool? 결과 반환 |
| `ShowMessageBoxAsync(...)` | 메시지 박스 종료. MessageBoxResult 반환 |
| `CloseAllAsync()` | 관리 중인 모든 창 종료. 거절되면 false |

owner VM을 지정하려면 `ShowWindowAsync(vm, ownerVm)` 또는 `ShowDialogAsync(vm, ownerVm)`를 사용합니다.

## 대화상자 예제

```csharp
using CommunityToolkit.Mvvm.Input;
using Stylet;
using System.Threading.Tasks;

public partial class EditorViewModel : Screen
{
    [RelayCommand]
    private Task<bool> AcceptAsync() => this.RequestCloseAsync(true);

    [RelayCommand]
    private Task<bool> CancelAsync() => this.RequestCloseAsync(false);
}
```

호출하는 비동기 메서드 안에서:

```csharp
bool? accepted = await this.windows.ShowDialogAsync(editor, this);
if (accepted == true)
{
    // 확정한 결과 반영
}
```

`windows`는 IWindowManager, `editor`는 EditorViewModel입니다. 일반 창으로 연 VM은 결과 없이 `RequestCloseAsync()`로 닫습니다.

메시지 박스는 `System.Windows`를 추가하고 다음처럼 호출합니다.

```csharp
MessageBoxResult answer = await this.windows.ShowMessageBoxAsync(
    "변경 내용을 버릴까요?", "확인", MessageBoxButton.YesNo);
```

## 닫기 순서

**종료 조건 확인 → VM 비활성화·종료 완료 → 실제 창 닫기** 순서입니다. 중복 요청은 진행 중인 종료 Task를 공유합니다.

WPF Closing 이벤트는 우선 취소하고, 정리가 끝나면 Dispatcher에서 창을 닫습니다. UI 이벤트의 오류는 로그에 기록하고, 명시적인 비동기 API 호출의 오류는 호출자에게 전달합니다. 다른 Closing 핸들러로 상충하는 종료 정책을 중복 적용하지 마세요.

VM이 Closed 상태여도 종료 훅과 실제 창 닫기는 아직 진행 중일 수 있습니다. 완료는 반환 Task로 확인합니다. 루트 VM은 WindowManager가 직접 Dispose하지 않고 DI 호스트가 소유합니다.

대화상자는 내부적으로 WPF의 모달 표시를 사용합니다. `.Wait()`·`.Result`로 UI 스레드를 막지 마세요. 정상 앱 종료는 [ShutdownAsync / ShutdownStyletAsync](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)를 사용합니다.
