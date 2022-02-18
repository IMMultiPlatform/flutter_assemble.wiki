项目中服务端接口返回的数据通常是 json 格式的，在 Dart 中，可以使用 json.decode 将 json 转换为对象。

```dart
Map<String, dynamic> jsonObj = json.decode(jsonStr);
```

json.decode 方法返回的是 dynamic 类型，意味着运行时才知道其类型。例如，通过 jsonObj[’name’] 获取 name 属性，不小心输入成 jsonObj[’nema’]，这种情况编译时不会报错，运行时值为 null，代码非常容易出错。

官方推荐使用 json 时，向需要转换的 Model 类添加 fromJson 和 toJson 方法，fromJson 将 json 字符串解析并构造此类的实例，toJson 将对象转换为 Map。

 

**手动写法**

```dart
class User {
	User(this.name, this.age);
	final String name;
	final int age;

	User.fromJson(Map<String, dynamic> json) {
		name = json['name'];
		age = json['age'];
	}

	Map<String, dynamic> toJson() => {
		"name":name,
		"age":age,
	};
}
```

**自动化**

在 pubspec.yaml 中添加依赖

```yaml
dependencies:
	json_annotation: 4.4.0

dev_dependencies:
	json_serializable: 6.1.4
	build_runner: 2.1.7
```

User 类修改为

```dart
import 'package:json_annotation/json_annotation.dart';

part 'user.g.dart';

// 这个标注是告诉生成器，这个类是需要生成 Model 类的
@JsonSerializable()
class User {
	User(this.name, this.age);
	final String name;
	final int age;

	factory User.fromJson(Map<String, dynamic> srcJson) => _$UserFromJson(srcJson);
		
	toJson() => _$UserToJson(this);
}
```

打开 Terminal 窗口中，在项目的根目录执行如下命令

```bash
flutter packages pub run build_runner build
```

这里提供一个根据 json 自动生成 Model 的网址 

[https://caijinglong.github.io/json2dart/index.html](https://caijinglong.github.io/json2dart/index.html)