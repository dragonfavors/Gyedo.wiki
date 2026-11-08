# 비동기 창과 대화상자

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

`IWindowManager`는 현재 WPF 구현입니다. ViewModel에 대응하는 View는 `Window`여야 합니다. 모든 표시 API는 Task를 반환합니다.

## 일반 창

```csharp
await this.windows.ShowWindowAsync(details);
await this.windows.ShowWindowAsync(details, this); // 명시적인 owner VM
```

View를 만들고 부모를 연결한 뒤 VM 활성화가 완료되면 창을 표시합니다. 반환되는 Task는 표시 완료를 나타내며 창이 닫힐 때까지 기다리지는 않습니다. VM에서 닫으려면 `await RequestCloseAsync()`를 사용합니다. 일반 창에는 대화상자 결과를 지정하지 않습니다.

## 대화상자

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

```csharp
bool? result = await this.windows.ShowDialogAsync(editor, this);
if (result == true)
{
    // 확정한 결과 반영
}
```

`ShowDialogAsync`는 활성화와 대화상자 종료를 기다리고 `bool?` 결과를 반환합니다. 내부 표시·모달 동작은 WPF Dispatcher와 네이티브 ShowDialog를 사용합니다. UI 스레드를 `Wait()`나 `Result`로 막지 마세요.

## 메시지 박스

```csharp
MessageBoxResult result = await this.windows.ShowMessageBoxAsync(
    "변경 내용을 버리고 닫을까요?", "확인", MessageBoxButton.YesNo);
```

이 예제에는 `System.Windows`가 필요합니다. 기본 메시지 박스는 `MessageBoxViewModel`과 `MessageBoxView`를 사용하며 버튼 라벨·기본 버튼·취소 버튼 등을 인자로 지정할 수 있습니다.

## 닫기 순서와 오류

사용자의 닫기 이벤트와 `RequestCloseAsync`는 `CanCloseAsync`를 확인합니다. 거절하면 창을 유지합니다. 허용되면 활성화 취소 → VM 비활성화·종료 → 실제 창 닫기 순서로 기다립니다. 중복 닫기 요청은 진행 중인 종료 Task를 공유합니다.

WPF Closing 이벤트는 우선 취소한 뒤, 정리가 끝나면 다음 Dispatcher 차례에서 실제 창을 닫습니다. 수명주기 오류가 나면 닫기를 완료하지 않고 로그에 남깁니다. 명시적으로 API를 호출한 코드는 Task의 오류를 처리할 수 있습니다. 임의의 다른 Closing 핸들러와 상충하는 종료 정책을 중복 적용하지 마세요.

`CloseAllAsync()`는 관리 중인 창들의 종료 조건을 먼저 확인하고 모두 닫습니다. 정상 앱 종료는 `ShutdownStyletAsync` 또는 `ShutdownAsync`를 사용하면 창 정리 이후 호스트 종료·폐기까지 기다립니다. Application.Shutdown 직접 호출이나 프로세스 강제 종료는 이 비동기 정리 순서를 우회합니다.

WindowManager는 루트 VM을 직접 Dispose하지 않습니다. DI가 소유한 VM의 폐기는 호스트가 담당합니다.
