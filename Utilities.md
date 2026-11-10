# 기타 도구

[문서 홈](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

속성 구독, 표시용 값, WPF 컨버터와 내부 로그를 보조합니다.

## 속성 변경 구독

INotifyPropertyChanged를 구현한 모델에 사용할 수 있습니다. 다음은 VM 메서드 안의 예입니다.

```csharp
IEventBinding binding = person.BindAndInvoke(
    x => x.Name,
    (_, change) => this.DisplayName = change.NewValue);

// 더 이상 구독하지 않을 때
binding.Unbind();
```

`person`은 Name 속성이 있는 모델입니다. Bind는 이후 변경부터, BindAndInvoke는 현재 값도 즉시 전달합니다. 구독을 필드에 보관하고 필요가 끝나면 Unbind합니다.

## 표시 문자열과 값

```csharp
var mode = LabelledValue.Create("빠른 모드", 1);
string label = mode.Label;
int value = mode.Value;
```

LabelledValue는 Label·Value 변경을 알리고 ToString으로 Label을 반환합니다. ObservableObject 기반이며 Screen의 별도 알림 Dispatcher는 없습니다.

## WPF 컨버터

`g`는 `https://github.com/dragonfavors/Gyedo` 네임스페이스입니다.

```xml
<TextBlock Text="처리 중"
           Visibility="{Binding IsBusy, Converter={x:Static g:BoolToVisibilityConverter.Instance}}" />
```

| 도구 | 용도 |
|---|---|
| BoolToVisibilityConverter | 값에 따라 Visible/Collapsed. InverseInstance와 표시값 설정 지원 |
| EqualityConverter | MultiBinding 값 비교. Invert 지원 |
| IconToBitmapSourceConverter | Icon을 BitmapSource로 변환 |
| DebugConverter | 값을 통과시키며 변환 내용을 로그로 출력 |
| RethrowingBinding | 소스 갱신 예외를 UI 스레드에서 다시 발생 |

BoolToVisibilityConverter는 null·0·빈 컬렉션도 false로 판별합니다. WPF Dispatcher에 연결된 컨버터 인스턴스를 여러 UI 스레드에서 공유하지 않습니다.

## 디자인 모드

XAML의 `d:DataContext="{d:DesignInstance local:ShellViewModel}"`을 사용할 수 있습니다. d·local 네임스페이스와 mc:Ignorable 설정도 필요합니다. 런타임 DI가 디자이너에서 자동 실행되지는 않으므로 필요한 디자인 모델을 따로 준비합니다.

코드에서는 WPF `DesignMode.IsEnabled`로 확인합니다. [DesignMode 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Gyedo.Samples.DesignMode)

## 로깅

```csharp
Gyedo.Logging.LogManager.Enabled = true;
```

Main이나 Bootstrapper.OnStart 등 관련 객체를 만들기 전에 설정합니다. 기본 출력은 TraceLogger입니다. 바꾸려면 Gyedo.Logging.ILogger를 구현해 LogManager.LoggerFactory에 지정합니다.

Generic Host의 `ILogger<T>`와 Gyedo 내부 로그는 별개이며 자동 연결하지 않습니다. 이미 생성된 객체의 로거도 나중에 설정을 바꾼다고 교체되지 않습니다.
