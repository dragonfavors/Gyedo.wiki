# 커스텀 Main

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

앱이 `Main`, 호스트 구성, 첫 화면 선택을 직접 관리하는 방식입니다. 업데이트 확인, 단일 실행 검사, 네이티브 DLL 경로 설정 등을 WPF 실행 전에 처리할 수 있습니다.

실행 가능한 전체 예제는 [CustomStartup](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.CustomStartup/App.xaml.cs)에 있습니다.

## 진입점 설정

일반 WPF 프로젝트에 `Stylet`을 참조한 뒤 프로젝트 파일에 추가합니다.

```xml
<PropertyGroup>
    <StartupObject>DemoApp.App</StartupObject>
</PropertyGroup>
<ItemGroup>
    <ApplicationDefinition Remove="App.xaml" />
    <Page Include="App.xaml" />
</ItemGroup>
```

`DemoApp.App`은 실제 App 클래스의 전체 이름으로 바꿉니다. `App.xaml`에는 일반 리소스만 두며 `StartupUri`와 `ApplicationLoader`를 넣지 않습니다.

## App이 호스트를 구성하기

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Stylet;
using System;
using System.Diagnostics;
using System.Windows;

namespace DemoApp;

public partial class App : Application
{
    public IHost Host { get; private set; } = null!;

    [STAThread]
    public static int Main(string[] args)
    {
        // 앱의 사전 작업. 실행하지 않을 조건이면 여기서 반환합니다.
        var app = new App();
        app.InitializeComponent();
        app.Host = Microsoft.Extensions.Hosting.Host.CreateDefaultBuilder(args)
            .UseContentRoot(AppContext.BaseDirectory)
            .ConfigureStylet(app, views => views.ViewModelNameSuffix = "VM")
            .ConfigureServices((_, services) => services.AddSingleton<MainVM>())
            .Build();
        return app.Run();
    }

    protected override async void OnStartup(StartupEventArgs e)
    {
        base.OnStartup(e);
        try
        {
            if (!await this.StartStyletAsync(this.Host))
                return;

            // 폰트·테마 등 화면 표시 전의 UI 초기화
            await this.Host.Services.GetRequiredService<IWindowManager>()
                .ShowWindowAsync(this.Host.Services.GetRequiredService<MainVM>());
        }
        catch (Exception exception)
        {
            Trace.TraceError("앱 시작 실패: {0}", exception);
            await this.ShutdownStyletAsync(1);
        }
    }
}
```

위 예시는 `MainVM : Screen`과 WPF `MainView`를 함께 작성한 경우입니다. 이름 접미사 설정이 `MainVM → MainView`를 연결합니다. 기본 규칙인 `MainViewModel → MainView`를 쓰면 옵션 설정을 생략합니다.

## 두 종류의 호스트 빌더

`Host.CreateApplicationBuilder`에도 같은 등록 API를 사용할 수 있습니다. 다음은 `Main` 안에서 호스트를 만드는 부분만 바꾼 예입니다.

```csharp
var builder = Microsoft.Extensions.Hosting.Host.CreateApplicationBuilder(args);
builder.ConfigureStylet(app);
builder.Services.AddSingleton<MainViewModel>();
app.Host = builder.Build();
```

이 경우 첫 화면 조회도 `MainViewModel`로 맞춥니다. 설정·로깅·서비스 구성은 앱이 원하는 순서로 작성합니다.

## 연결과 소유권

- `ConfigureStylet`은 호스트당 한 번 호출합니다. 첫 VM은 자동 등록하지 않습니다.
- `StartStyletAsync`는 같은 Application으로 구성한 호스트를 WPF UI 스레드의 `OnStartup`에서 연결합니다.
- Dispatcher, ViewManager 리소스, 기본 Conductor 스타일이 연결됩니다. 기존 앱 리소스는 유지합니다.
- 시작 중 호스트가 종료를 요청하면 `false`를 반환합니다. 이때 화면을 만들지 않습니다.
- 연결 후에는 Stylet이 호스트 시작·정상 종료·폐기를 담당합니다. `Host.StartAsync`를 미리 호출하거나 중복 폐기하지 않습니다.
- 종료는 `ShutdownStyletAsync()` 또는 `IHostApplicationLifetime.StopApplication()`을 사용합니다.

App 생성자에서 호스트를 미리 빌드해도 됩니다. WPF 수명 연결은 `StartStyletAsync` 시점에 수행하므로 `InitializeComponent`로 설정한 `ShutdownMode`를 반영합니다.

업무 로직의 서비스 등록은 명시적으로 작성합니다. 어셈블리를 자동 검색해 모든 VM을 DI에 등록하는 기능은 제공하지 않습니다.

[다음: 호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)
