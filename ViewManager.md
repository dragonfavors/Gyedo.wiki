# ViewModel과 View 연결

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

앱이 ViewModel을 만들고, `ViewManager`가 대응하는 View를 찾아 연결합니다. VM은 WPF View 객체를 직접 소유하지 않습니다.

## 기본 이름 규칙

| ViewModel | View |
|---|---|
| `DemoApp.ShellViewModel` | `DemoApp.ShellView` |
| `DemoApp.ViewModels.ProfileViewModel` | `DemoApp.Views.ProfileView` |

View는 설정된 ViewAssemblies와 모델 자신의 어셈블리에서 검색합니다. 자식 화면은 보통 `UserControl`, 별도 창은 `Window`로 만듭니다. 이름이 맞아도 타입이 해당 UI 용도에 맞아야 합니다.

`ViewManager`는 View 생성, `InitializeComponent`, `DataContext` 연결을 처리합니다. 기본 MainWindow 이름을 그대로 사용할 때 `MainWindowViewModel`이 자동으로 `MainWindow`에 연결되는 것은 아닙니다. 기본 규칙이면 `MainWindowView`를 찾으므로 이름을 맞추거나 접미사를 설정하세요.

## 이름과 어셈블리 설정

커스텀 Main의 호스트 구성 예:

```csharp
builder.ConfigureStylet(app, views =>
{
    views.ViewModelNameSuffix = "VM";
    views.ViewNameSuffix = "View";
    views.ViewAssemblies.Add(typeof(SomeFeatureView).Assembly);
});
```

이 설정은 `MainVM → MainView`를 뜻합니다. `SomeFeatureView`는 앱에서 사용하는 실제 View 타입으로 바꿉니다.

Bootstrapper에서는 `ConfigureServices`에서 원하는 `ViewManagerConfig`를 등록할 수 있습니다. 기본 ViewFactory는 서비스 등록을 먼저 조회하고, 미등록 View는 생성자 주입으로 생성합니다.

더 복잡한 규칙은 ViewManager를 상속해 `LocateViewForModel`을 재정의합니다. [사용자 지정 탐색 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.OverridingViewManager/CustomViewManager.cs)을 참고하세요.

## 콘텐츠에 자식 VM 표시

```xml
<ContentControl s:View.Model="{Binding ActiveItem}" />
```

`s`는 `https://github.com/canton7/Stylet` 네임스페이스입니다. 대상 컨트롤에는 콘텐츠 속성이 있어야 합니다. `View.Model`로 Window를 콘텐츠 안에 넣을 수는 없으며, 창 표시는 WindowManager를 사용합니다.

## View 재사용과 해제

- Screen처럼 `IScreenState`를 구현한 모델은 연결된 View를 재사용합니다.
- 일반 POCO 모델은 표시할 때마다 새 View를 만들 수 있습니다.
- 같은 Screen을 두 컨테이너에 동시에 표시하려면 각각의 VM 인스턴스를 사용합니다.
- Screen이 닫히면 이전 View 캐시와 로딩 연결을 해제합니다. 비활성화만 할 때는 재사용할 수 있도록 유지합니다.
- 닫힌 뒤 다시 활성화하는 VM은 폐기되지 않은 객체여야 합니다.

WPF 전용 코드에서 연결된 View를 조회할 때는 `IViewManager.GetView(model)`을 사용합니다. 미연결 모델과 일반 POCO 모델에는 null이 반환될 수 있습니다.

직접 생성한 View를 연결하려면 `BindViewToModel(view, model)`을 사용합니다. WPF 커스텀 모델의 선택적 `IViewAware`도 남아 있지만, 공통 `Screen`과 `IScreen`은 이 인터페이스를 상속하지 않습니다.

## View 로딩

WPF의 Loaded를 공통 `IViewLifecycleAware.ViewLoaded()`로 전달합니다. 이 알림 자체가 VM을 활성화하지 않습니다. Screen의 종료 요청은 `ViewReleaseRequested`를 통해 종료 콜백보다 먼저 이전 연결을 해제합니다.

디자인 모드와 View를 찾지 못하는 문제는 [기타 도구](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Utilities)와 [문제 해결](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Troubleshooting)을 참고하세요.
