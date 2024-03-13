# Flutter Coding Guide

Created By: kazoh/변동언<br>
Created: 2023년 10월 6일 오전 11:23

# 1.  코딩 스타일

## 1-1. 기본 코딩 스타일

본 문서에 없는 내용의 경우 기본적으로 [Dart Style](https://dart.dev/effective-dart/style) 및 [Flutter Style guide](https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo)를 따른다.

## 1-2. Tab

- tab은 space 2칸을 사용하다.

```dart
// bad
void foo(){
****final name;
}
// bad
void foo(){
*final name;
}
// good
void foo(){
**final name;
}
```

## 1-3. var는 사용하지 않으며, dynamic은 꼭 필요한 경우에만 사용

## 1-4. 상수는 ALL_UPPERCASE(대문자 + 언더스코어)로

- 상수는 ALL_UPPERCASE(대문자 + 언더스코어)로만 명명한다.
- 이렇게하면 코드 전체에서 사용되는 상수의 불변성이 분명해진다.

```dart
// bad
const maxNumber = 5;

// good
const MAX_NUMBER = 5;
```

## 1-5. **Single Quotes를 사용하자**

- 큰 따옴표 대신 작은 따옴표 사용하자.

```dart
// bad
let directive = "No identification of self or mission.";

// bad
let saying = "Say it ain\u0027t so.";

// good
let directive = 'No identification of self or mission.';

// good, 내부에 싱글 쿼터가 있는 경우 예외적으로 더블 쿼터 사용
let saying = "Say it ain't so";
```

## 1-6. if 문

### 1-6-1. 항상 중괄호를 사용하자

```dart
// bad
if (disable) return;

// good
if (disable) {
	return; 
}
```

### 1-6-2. if…else는 꼭 필요한 경우에만 사용하자

```dart
// bad
if (disable) {
	return null;
} else {
	return Text('active');
}

// good
if (disable) {
	return null;
}

return Text('active');
```

### 1-6-3. 조건식에 await는 사용하지 않는다.

```dart
// bad
if (await prepareGame(ref) == false) {
  return;
}

// good
final hasPreparedGame = await prepareGame(ref);
if (hasPreparedGame == false) {
  return;
}
```

## 1-7. Tailing Comma 사용

- 인자가 많아 가독성이 떨어질 경우 테일링 콤마를 사용한다.

```dart
// bad
AppBar( title: Text('title'), backgroundColor: Colors.amber );

// not bad
AppBar( title: Text('title') );

// good
AppBar(
  title: Text('title'),
  backgroundColor: Colors.amber,
);
```

## 1-8. 타입이 명확한 경우에는 생략한다.

```dart
// not good
final int page = 0;

// good
final page = 0;
```

# 2. 클래스 및 위젯

## 2-1. 파일

- 특별한 이유가 없다면 1클래스 1파일로 작성한다.
- 파일 이름은 소문자와 _로 작성한다. ClassName을 정의한 파일이라면 class_name.dart
- 하나의 파일에 여러 class를 작성한 경우 메인이 되는 클래스 이름으로 파일 이름을 작성한다.
- part of는 가독성을 헤치므로 사용하지 않는다.

## 2-2. import 순서

```dart
// dart:
import 'dart:async';
import 'dart:html';

// package:
import 'package:bar/bar.dart';
import 'package:foo/foo.dart';

// 내부 리소스
import 'util.dart';
```

## 2-3. 구조

클래스 및 위젯은 아래 순서로 작성한다.

```dart
Class ClassName {
	// 생성자

	// static 메소드

	// final 필드

	// private 필드

	// getter

	// setter

	// const properties 및 read-only properties

	// 메소드

	// build 등 위젯 및 State 관련 함수 ( 위젯의 경우 위젯 라이프 사이클 순서로 작성 )

	// 내부용 빌드 함수 (_buildLayout)
}
```

## 2-3. 문서화 주석 사용

참고: 

[[Dart/Document] Effective Dart: Documentation 정리](https://blog.terry1213.com/dart/dart-flutter-effective-dart-documentation/)

```dart
// GOOD:

/// An object representing a sequence of recorded graphical operations.
///
/// To create a [Picture], use a [PictureRecorder].
///
/// A [Picture] can be placed in a [Scene] using a [SceneBuilder], via
/// the [SceneBuilder.addPicture] method. A [Picture] can also be
/// drawn into a [Canvas], using the [Canvas.drawPicture] method.
abstract class Picture ...
```

## 2-4. Stateless를 사용하자

- 꼭 필요한 경우가 아니라면 Stateless 위젯으로 작성한다.

## 2-5. 무거운 작업에는 isolate

- 무거운 작업을 해야 한다면 [isolate](https://dart-ko.dev/language/concurrency)를 고려한다.

## 2-6. build 함수 내에서는 복잡한 연산을 하지 않는다.

# 3. MVVM

기존 작성된 코드의 경우 적용 요청이 있을 때까지 아래 내용을 적용하지 않는다. 

참고: 

[MVVM Pattern in Flutter 2 - Domain, Repository, DataSource](https://velog.io/@mm723/MVVM-Pattern-in-Flutter-2)

![MVVM](https://github.com/meteora-games/alpha_male_wiki/blob/main/photo_2024-03-13%2003.06.23.jpeg)

## 3-1. View

뷰는 프로바이더로 부터 상태를 받아 화면을 그리고, 유저 액션을 ViewModel에 전달한다.

뷰에서는 절대 프로바이더의 상태 또는 뷰 모델의 상태를 조작하지 않는다.

상태 변경이 필요한 경우에는 뷰모델에 요청한다.

## 3-2. Provider

프로바이더는 뷰의 상태를 갱신한다.

뷰모델에 의해 갱신된다.

뷰모델과 별도로 프로바이더를 두는 이유는 뷰에 여러 위젯이 포함되어 있어 뷰의 상태를 여러 뷰모델이 관리하게 되는 것을 방지하기 위함이다.

## 3-3. View Model

뷰모델은 프로바이더를 갱신하며, 뷰로부터 액션을 처리한다.

기본적으로 뷰와 뷰모델은 1:1 관계이다.

뷰모델은 여러 개의 프로바이더를 가질 수 있다.

뷰모델은 여러 개의 서비스를 가질 수 있다.

뷰모델 자체가 프로바이더일 필요는 없으나, [싱글톤 패턴을 대체](https://anpigon.tistory.com/350)하기 위해 프로바이더로 구현한다.

## 3-4. Service

서비스는 관련있는 Use Case들을 묶어 놓은 개체이다.

뷰모델에 요청에 의해 저장소에 데이터를 요청한다.

## 3-5. Repository

저장소는 서비스에서 필요로 하는 데이터를 데이터 소스로부터 가져오기 위한 인터페이스이다.

저장소는 서비스 별로 구현한다.

## 3-6. Data Source

### 3-6-1. Local Data Source

로컬 데이터 소스는 hive, shared_preferences 등 로컬에 저장된 데이터에 대한 CRUD를 제공한다.

### 3-6-2. Remote Data Source

리모트 데이터 소스는 swagger를 이용한 api 인터페이스이다.

swagger에 의해 자동 생성된다.

## 3-7. 샘플코드

```dart
// 추후 작성함
```