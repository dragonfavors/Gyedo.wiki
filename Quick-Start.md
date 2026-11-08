# 빠른 시작

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

Windows와 .NET 10 SDK를 준비합니다. 이 예시는 일반 WPF 프로젝트 `DemoApp`에 현재 저장소를 연결합니다. 자동 생성된 기본 파일은 아래 내용으로 바꾸거나 이름을 변경합니다.

## 1. 프로젝트와 참조

```powershell
dotnet new wpf -n DemoApp -f net10.0
cd DemoApp
dotnet add reference "<저장소 경로>\Stylet\Stylet.csproj"
dotnet add package CommunityToolkit.Mvvm --version 8.4.2
```

`<저장소 경로>`를 실제 복제한 위치로 바꿉니다. 프로젝트의 대상은 `net10.0-windows`, `UseWPF`는 `true`여야 합니다. Toolkit 특성을 쓰는 앱에는 위처럼 패키지를 직접 참조합니다.

## 2. App.xaml

기존 `StartupUri`를 제거합니다. `App.xaml.cs`는 `public partial class App : Application`을 그대로 유지합니다.

```xml
<Application x:Class="DemoApp.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:s="https://github.com/canton7/Stylet"
             xmlns:local="clr-namespace:DemoApp">
    <Application.Resources>
        <s:ApplicationLoader>
            <s:ApplicationLoader.Bootstrapper>
                <local:Bootstrapper />
            </s:ApplicationLoader.Bootstrapper>
        </s:ApplicationLoader>
    </Application.Resources>
</Application>
```

XAML의 `https://github.com/canton7/Stylet`은 어셈블리에 등록된 네임스페이스 이름입니다. 해당 주소에서 코드를 내려받는 동작이 아닙니다.

## 3. Bootstrapper.cs

```csharp
namespace DemoApp;

public class Bootstrapper : Stylet.Bootstrapper<ShellViewModel>
{
}
```

기본 루트 VM과 화면 관리 서비스는 자동 등록됩니다. 다른 생성자 의존성은 [ConfigureServices](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)에서 등록합니다.

## 4. ShellViewModel.cs

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;
using System.Threading.Tasks;
using Stylet;

namespace DemoApp;

public partial class ShellViewModel : Screen
{
    private readonly IWindowManager windows;

    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(GreetCommand))]
    private string name = "";

    public ShellViewModel(IWindowManager windows)
    {
        this.windows = windows;
        this.DisplayName = "첫 Stylet 앱";
    }

    private bool CanGreet() => !string.IsNullOrWhiteSpace(this.Name);

    [RelayCommand(CanExecute = nameof(CanGreet))]
    private async Task GreetAsync() => await this.windows.ShowMessageBoxAsync($"안녕하세요, {this.Name}님!");
}
```

## 5. ShellView

기본 `MainWindow.xaml`과 `.xaml.cs`를 `ShellView.xaml`과 `.xaml.cs`로 바꿉니다. 클래스명과 생성자명도 함께 변경합니다.

`ShellView.xaml`:

```xml
<Window x:Class="DemoApp.ShellView"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Width="400" Height="200">
    <StackPanel Margin="24">
        <TextBox Text="{Binding Name, UpdateSourceTrigger=PropertyChanged}" />
        <Button Content="인사" Command="{Binding GreetCommand}" Margin="0,12,0,0" />
    </StackPanel>
</Window>
```

`ShellView.xaml.cs`:

```csharp
using System.Windows;

namespace DemoApp;

public partial class ShellView : Window
{
    public ShellView() => this.InitializeComponent();
}
```

## 6. 실행

```powershell
dotnet run
```

호스트 서비스가 시작된 뒤 `ShellViewModel`을 생성하고 이름이 대응하는 `ShellView`를 표시합니다. DataContext와 창 제목도 연결합니다. 닫을 때는 화면 종료 후 호스트를 정리합니다.

`Main`에서 업데이트·권한·단일 실행 검사부터 제어하려면 [커스텀 Main](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Custom-Main)을 사용하세요. 두 초기화 방식을 동시에 적용하지 않습니다.

## 로컬 패키지와 템플릿

소스 대신 패키지를 쓰려면 저장소에서 직접 빌드합니다.

```powershell
dotnet pack Stylet.Core/Stylet.Core.csproj -c Release -o artifacts/packages
dotnet pack Stylet/Stylet.csproj -c Release -o artifacts/packages
dotnet pack StyletTemplates/StyletTemplates.csproj -c Release -o artifacts/packages
```

앱의 NuGet 원본에 위 출력 폴더와 필요한 외부 패키지 원본을 추가합니다. 버전은 프로젝트의 `VersionPrefix`를 확인합니다. 현재 기본값은 `0.0.0`이며, 이는 공개 배포 버전을 뜻하지 않습니다.

저장소의 템플릿 소스를 `dotnet new install <경로>`로 설치할 수도 있습니다. 생성된 프로젝트는 이 포크의 `Stylet` 패키지를 요구하므로, 로컬 패키지 원본을 설정하거나 해당 패키지 참조를 프로젝트 참조로 교체하세요.

[샘플 Hello](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.Hello/ShellViewModel.cs) · [다음: 호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)
