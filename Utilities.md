# 기타 도구

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

## 속성 변경 구독

ObservableObject 등 INotifyPropertyChanged를 구현한 객체에 사용할 수 있습니다. 다음은 VM 메서드 안의 예입니다.

```csharp
IEventBinding binding = person.BindAndInvoke(
    x => x.Name,
    (_, change) => this.DisplayName = change.NewValue);

// 구독이 더 필요하지 않을 때
binding.Unbind();
```

`person`은 Name 속성이 있는 모델입니다. `Bind`는 이후 변경부터, `BindAndInvoke`는 현재 값도 즉시 전달합니다. 구독을 필드에 보관하고 적절한 종료 시점에 Unbind합니다. 과거 BindWeak는 제거했습니다.

## LabelledValue

표시 문자열과 실제 값을 함께 보관합니다.

```csharp
var mode = LabelledValue.Create("빠른 모드", 1);
string label = mode.Label;
int value = mode.Value;
```

Label과 Value 변경을 알리며 ToString은 Label을 반환합니다. 현재는 Toolkit ObservableObject 기반입니다.

## WPF 컨버터

XAML에 `xmlns:s="https://github.com/canton7/Stylet"`를 선언합니다.

```xml
<TextBlock Text="처리 중"
           Visibility="{Binding IsBusy, Converter={x:Static s:BoolToVisibilityConverter.Instance}}" />
```

| 도구 | 용도 |
|---|---|
| BoolToVisibilityConverter | 표시 여부 변환. InverseInstance와 TrueVisibility/FalseVisibility 설정 제공 |
| EqualityConverter | MultiBinding 값들이 같은지 비교. Invert 지원 |
| IconToBitmapSourceConverter | System.Drawing.Icon을 WPF BitmapSource로 변환 |
| DebugConverter | 값을 그대로 통과시키며 변환 내용을 로그로 출력 |
| RethrowingBinding | 바인딩 소스 갱신 예외를 UI 스레드에서 다시 발생 |

BoolToVisibilityConverter는 bool뿐 아니라 null, 숫자 0, 빈 컬렉션 등도 판별합니다. EqualityConverter는 입력값의 null 가능성을 고려해 사용합니다.

컨버터 인스턴스 일부는 WPF Dispatcher에 연결됩니다. 여러 UI 스레드나 테스트 스레드에서 같은 싱글턴을 공유하지 않도록 주의합니다.

## 디자인 모드

```xml
d:DataContext="{d:DesignInstance local:ShellViewModel}"
```

위 속성을 사용할 때 `d`, `local` 네임스페이스와 `mc:Ignorable="d"`도 선언합니다. 실제 디자인 데이터 생성이 필요하면 별도의 디자인 모델이나 생성 가능한 모델을 준비합니다. 런타임 DI가 디자이너에서 자동 실행되는 것은 아닙니다.

WPF 디자인 모드 확인은 `DesignMode.IsEnabled`입니다. View.Model의 디자인 모드 대체 표시도 제공합니다. [디자인 모드 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.DesignMode)을 참고하세요.

## 로깅

Generic Host의 ILogger<T>와 기존 Stylet 내부 로깅은 별개입니다. 서로 자동 연결하지 않습니다.

Stylet 내부 로그를 켜려면 앱의 Main 또는 Bootstrapper.OnStart처럼 관련 객체를 만들기 전의 시점에 설정합니다.

```csharp
Stylet.Logging.LogManager.Enabled = true;
```

기본 LoggerFactory는 TraceLogger를 만듭니다. 원하는 출력으로 연결하려면 `Stylet.Logging.ILogger` 구현을 만들고 `LogManager.LoggerFactory`에 지정합니다. 기존 객체가 이미 받은 로거는 설정을 나중에 바꿔도 자동 교체되지 않습니다.

[다음: 문제 해결](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Troubleshooting)
