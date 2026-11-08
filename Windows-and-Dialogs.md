# 창과 대화상자

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

WPF VM에 `IWindowManager`를 생성자로 주입합니다. VM에 대응하는 Window View가 있어야 합니다.

## 일반 창

다음은 IWindowManager를 주입받은 VM 메서드 안의 예입니다.

```csharp
var details = new DetailsViewModel();
this.windows.ShowWindow(details);
```

`DetailsViewModel`에 대응하는 `DetailsView : Window`를 작성합니다. 창은 닫힐 때까지 호출을 막지 않습니다. VM에서 닫으려면 `RequestClose()`를 사용합니다.

소유 창을 지정할 수도 있습니다.

```csharp
this.windows.ShowWindow(details, this);
```

소유 VM은 같은 ViewManager에 Window가 연결된 Screen 또는 WPF IViewAware여야 합니다. 지정된 모델에서 Window를 찾을 수 없으면 현재 활성 창을 기준으로 처리합니다.

## 결과를 반환하는 대화상자

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;
using Stylet;

public partial class EditNameViewModel : Screen
{
    [ObservableProperty]
    private string name = "";

    [RelayCommand]
    private void Accept() => this.RequestClose(true);

    [RelayCommand]
    private void Cancel() => this.RequestClose(false);
}
```

대응하는 `EditNameView : Window`에서 `Name`, `AcceptCommand`, `CancelCommand`에 바인딩합니다. 호출 측은 다음처럼 결과를 확인합니다.

```csharp
var editor = new EditNameViewModel();
bool? result = this.windows.ShowDialog(editor, this);
if (result == true)
    this.Name = editor.Name;
```

현재 `ShowDialog`는 WPF의 동기 API이며 반환 타입은 `bool?`입니다. `true`일 때만 확정으로 처리하면 됩니다. 일반 `ShowWindow`로 연 창에는 대화상자 결과를 지정하지 않습니다.

## 메시지 박스

```csharp
using System.Windows;

MessageBoxResult result = this.windows.ShowMessageBox(
    "파일을 삭제할까요?",
    "삭제 확인",
    MessageBoxButton.YesNo,
    MessageBoxImage.Question);

if (result == MessageBoxResult.Yes)
{
    // 삭제 실행
}
```

기본 메시지 박스는 `MessageBoxViewModel`과 `MessageBoxView`를 사용합니다. 기본 버튼·취소 버튼·라벨 등도 ShowMessageBox의 인자로 지정할 수 있습니다.

교체가 필요하면 `IMessageBoxViewModel`을 DI에 등록하고 구현에 맞는 View를 제공합니다. 기본 View를 그대로 쓸 때는 그 View가 요구하는 모델과 버튼 동작을 유지해야 합니다.

## 닫기와 정리

WindowManager는 ViewModel의 부모 역할을 연결하고 창 상태에 맞춰 활성화·비활성화·종료를 전달합니다. 사용자의 창 닫기와 `RequestClose`는 `CanCloseAsync`로 확인합니다.

창이 닫힌다고 VM의 IDisposable까지 WindowManager가 호출하지는 않습니다. 직접 만든 VM은 호출 측이, DI가 만든 VM은 컨테이너/Scope가 정리합니다. 비동기 폐기가 필요한 Scope는 [호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)의 예를 참고하세요.

모든 창 조작은 WPF UI 스레드에서 수행합니다. 현재 공통 비동기 대화상자 API나 Avalonia 창 구현은 제공하지 않습니다.

[HelloDialog 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.HelloDialog/ShellViewModel.cs)
