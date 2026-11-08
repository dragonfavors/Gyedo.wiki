# 화면 전환과 탭

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

Conductor는 자식 VM의 부모가 되어 활성화·비활성화·종료를 관리합니다. Conductor 자신도 Screen이므로 창의 루트 VM이나 다른 Conductor의 자식으로 사용할 수 있습니다.

## 종류 선택

| 타입 | 용도 | 다른 화면을 활성화할 때 |
|---|---|---|
| `Conductor<T>` | 한 화면을 교체 | 이전 화면을 종료 |
| `Conductor<T>.Collection.OneActive` | 탭·목록 | 이전 화면은 비활성화하고 보관 |
| `Conductor<T>.Collection.AllActive` | 여러 패널 | 여러 자식을 함께 활성화 |
| `Conductor<T>.StackNavigation` | 앞으로 이동·뒤로 가기 | 이전 화면을 이력에 보관 |

`T`는 보통 `Screen` 또는 `IScreen`을 사용합니다. 일반 참조 타입도 담을 수 있지만 화면 인터페이스를 구현하지 않으면 수명주기 콜백은 적용되지 않습니다.

## 한 화면 교체

다음은 `HomeViewModel`, `SettingsViewModel`이 Screen을 상속하고 대응하는 UserControl View가 있을 때의 예입니다.

```csharp
using CommunityToolkit.Mvvm.Input;
using Stylet;

public partial class ShellViewModel : Conductor<IScreen>
{
    public ShellViewModel() => this.ActivateItem(new HomeViewModel());

    [RelayCommand]
    private void OpenSettings() => this.ActivateItem(new SettingsViewModel());
}
```

루트 View의 콘텐츠 영역:

```xml
<ContentControl s:View.Model="{Binding ActiveItem}" />
```

상위 XAML에 `xmlns:s="https://github.com/canton7/Stylet"`를 선언합니다. 이전 화면이 종료를 거절하면 교체되지 않습니다.

## 탭

```csharp
using Stylet;

public class ShellViewModel : Conductor<IScreen>.Collection.OneActive
{
    public ShellViewModel(HomeViewModel home, SettingsViewModel settings)
    {
        this.Items.Add(home);
        this.Items.Add(settings);
        this.ActivateItem(home);
    }
}
```

생성자에 주입하는 자식 VM도 DI에 등록합니다. 위 예제의 자식이 DI 소유의 IDisposable이라면 `DisposeChildren = false`와 [Scope 정리 정책](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)이 필요합니다.

```xml
<TabControl Style="{StaticResource StyletConductorTabControl}" />
```

기본 스타일은 `Items`, `ActiveItem`, 자식의 `DisplayName`에 연결합니다. `ApplicationLoader` 또는 `StartStyletAsync`가 스타일을 제공합니다.

`ActivateItem(tab)`은 Items에 없는 자식도 추가합니다. 탭을 닫을 때는 `CloseItem(tab)` 또는 자식의 `RequestClose()`를 사용합니다.

## 모든 패널 활성화

`Conductor<IScreen>.Collection.AllActive`에 패널 VM들을 추가합니다. 부모가 활성화되면 모든 자식이 활성화됩니다.

```xml
<ItemsControl Style="{StaticResource StyletConductorItemsControl}" />
```

배치와 스크롤 등 실제 UI 모양은 앱에서 구성합니다.

## 스택 탐색

`Conductor<IScreen>.StackNavigation`은 `ActivateItem(next)`으로 이동하고 `GoBack()`으로 현재 화면을 닫은 뒤 이전 화면으로 돌아갑니다.

- `ActivateItem`: 이전 화면을 닫지 않고 이력에 보관
- `GoBack`: 현재 화면의 종료 확인 후 이전 화면으로 복귀
- `Clear`: 현재 화면은 두고 이력의 화면들을 종료·정리

## 종료 확인과 비동기 처리

`Items.Remove`, `Items.Clear`, 스택의 `Clear`는 종료 확인을 위한 API가 아닙니다. 종료 거절이 필요한 흐름에서는 `CloseItem` 또는 `RequestClose`를 사용하세요.

현재 `ActivateItem`/`CloseItem`/`GoBack`은 호출자가 await할 수 있는 API가 아닙니다. 내부에서 `CanCloseAsync`를 기다릴 수 있으므로 호출 직후 상태가 이미 바뀌었다고 가정하지 않습니다. 필요한 처리는 상태 알림이나 별도의 앱 탐색 서비스에서 조율합니다.

부모가 비활성 상태이면 자식을 선택해도 곧바로 활성화하지 않습니다. 부모가 활성화될 때 자식도 활성화됩니다. 부모의 훅을 재정의하면 base 호출을 유지하세요.

[탭 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.TabNavigation/ShellViewModel.cs) · [탐색 서비스 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.NavigationController/NavigationController.cs)
