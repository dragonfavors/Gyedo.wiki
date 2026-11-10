# ViewModel과 View 연결

[문서 홈](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

ViewManager가 VM 이름으로 View를 찾고 DataContext를 연결합니다. 별도 창은 Window, 자식 화면은 보통 UserControl로 만듭니다.

## 이름 규칙

| ViewModel | 기본 View |
|---|---|
| DemoApp.ShellViewModel | DemoApp.ShellView |
| DemoApp.ViewModels.ProfileViewModel | DemoApp.Views.ProfileView |

View는 설정한 ViewAssemblies와 VM 자신의 어셈블리에서 찾습니다. 기본 MainWindow를 그대로 쓴다면 이름을 맞춰야 합니다. MainWindowViewModel에 대응하는 기본 이름은 MainWindowView입니다.

커스텀 Main에서 접미사를 바꾸는 예입니다.

```csharp
builder.ConfigureGyedo(app, views =>
{
    views.ViewModelNameSuffix = "VM";
    views.ViewNameSuffix = "View";
});
```

이 설정은 MainVM을 MainView에 연결합니다. 추가 View 어셈블리는 `views.ViewAssemblies.Add(typeof(SomeView).Assembly)`로 지정합니다. Bootstrapper에서는 원하는 ViewManagerConfig를 서비스로 등록할 수 있습니다.

복잡한 규칙은 ViewManager의 LocateViewForModel을 재정의합니다. [탐색 규칙 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Gyedo.Samples.OverridingViewManager/CustomViewManager.cs)

## 자식 화면 표시

XAML에 `xmlns:g="https://github.com/dragonfavors/Gyedo"`를 선언합니다.

```xml
<ContentControl g:View.Model="{Binding ActiveItem}" />
```

ViewManager가 View를 생성·초기화하고 콘텐츠에 넣습니다. Window는 콘텐츠 안에 넣을 수 없으므로 [WindowManager](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Windows-and-Dialogs)를 사용합니다.

## 재사용과 해제

- Screen처럼 IScreenState를 구현한 VM은 View를 캐시합니다. 비활성화에서는 유지하고 닫을 때 해제합니다.
- 하나의 Screen/View를 두 부모 위치에 동시에 넣지 않습니다. 별도 VM 인스턴스를 사용하세요.
- 일반 POCO 모델은 캐시하지 않아 여러 View를 만들 수 있습니다.
- `IViewManager.GetView(vm)`으로 연결된 View를 조회하고, 직접 만든 View는 `BindViewToModel(view, vm)`으로 연결합니다.

코어 Screen은 WPF View를 보관하지 않습니다. 선택적 WPF IViewAware는 별도 계약입니다.

Loaded 이벤트는 `IViewLifecycleAware.ViewLoadedAsync()`를 통해 `OnViewLoadedAsync()`로 전달합니다. 이 호출 자체가 화면을 활성화하지는 않습니다. 종료 시에는 `OnClosedAsync` 전에 ViewReleaseRequested로 이전 연결을 해제합니다.
