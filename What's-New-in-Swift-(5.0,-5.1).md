# [ABI Stability]

ABI란 Application Binary Interface, 응용 프로그램과 라이브러리 사이에 필요한 저 수준 인터페이스에 대한 정의이다. 기계코드에 대한 통신 규칙을 정의하며, 프레임워크 또는 라이브러리들의 구성요소는 이 binary language를 사용하여 서로 통신한다. 프로그램을 나타내는 세부사항을 Run time에 기입하며, Run time에 컴파일된 코드가 상호작용할 수 있다.

## Keynote

1. ABI stability를 지원함으로써 버전 호환이 된다. (Migration 과정이 개선될 것이다.)
2. 개발자는 Swift로 작성된 closed source 3rd-party libraries를 만들고, 이를 미리 컴파일된 framework로 배포할 수 있다. 이는 현재(ABI 안정화 이전), Objective-C에만 가능했었다. framework 제작자는 소스파일 대신, 미리 컴파일된(Pre-compiled) 바이너리를 제공할 수 있으므로, 외부 dependencies를 프로젝트에 통합(integrate)해야 하는 경우, 빌드시간이 훨씬 빨라질 수 있다.
3. 번들 size가 줄어든다. frameworks 폴더에 swift 표준 라이브러리를 더이상 포함할 필요가 없기 때문에, 앱의 크기도 줄어든다.

<br/>

## ABI의 기능
1. CPU명령어(registers, stack organization, memory access type)
2. calling convention (함수 호출, arguments 전달, 값 리턴)
3. OS에 대한 시스템호출
4. Data layout
5. Type metadata
6. mangling
7. runtime
8. standard library
<br/>

## ABI Stability 두 가지 목표

### 1. Source compatibility(소스 호환성)

최신 컴파일러가 이전 버전의 Swift로 작성된 코드를 컴파일 할 수 있는 것을 의미, Swift 개발자가 새로운 Swift 버전이 나왔을 때, 새 버전으로 Migration해야 할 때의 번거로움을 줄이는데 그 목적이 있다.

이 Source compatibility가 없으면 내 모든 소스들과 패키지를 동일한 버전의 Swift로 작성해야하는 버전 잠금(Version-lock)에 직면하게 된다. 근데 Source compatibility가 있다면 여러 Swift 버전에서 단일 코드 기반을 유지하면서 새로운 버전의 Swift를 사용할 수 있다.

### 2. Binary framework & runtime compatibility

Binary framework & runtime compatibility를 통해서 여러 Swift 버전에서 작동하는 binary form의 framework를 배표할 수 있다.
예를들어 앱에 third party framework를 추가하고 이 third party framework가 Swift4.0으로 작성되어있다고 가정하면 사용 버전을 Swift4.2로 업데이트를 하게된다면 Error가 발생할 여지가 생긴다. 하지만 Binary framework & runtime compatibility가 있으면 문제가 발생하지 않는다.

Binary framework에는 framework API의 소스레벨 정보를 전달하는 Swift Module 파일과 Run time에 로드되는, 컴파일 된 구현을 제공하는 공유 라이브러리가 모두 포함된다. 

즉, Binary framework = Swift Module file + 공유 라이브러리

**Binary framework 두 가지 목표**
1. Module format stability(모듈 형식 안정성)은 프레임워크의 공용 인터페이스에 대한 컴파일러의 표현인 모듈 파일을 안정화 시킨다.
2. ABI stability는 다른 Swift 버전으로 컴파일 된 앱과 라이브러리 간이 Binary compatibility를 가능하게 한다.

<br/>

_**Swift 5.0 이전 버전의 Swift는 ABI stability을 지원하는 언어가 아니기 때문에, 모든 바이너리(APP)는 자체적인 Swift Dynamic Library 버전을 번들로 제공한다.**_

> f.e.) Swift 3.0 APP1 / Swift 3.2 APP2
>
> APP1 : Swift 3.0 Dynamic Library (3.0 ABI 포함) Bundle <br/>
> APP2 : Swift 3.2 Dynamic Library (3.2 ABI 포함) Bundle
>
> Swift는 iOS에 종속되어 있는 것이 아니기 때문에, 앱 내에 각각 존재한다. 왜냐하면 Swift가 ABI stability를 지원하고 있지 않기 때문에, 다른 버전의 OS에서 실행되려면 모든 바이너리(앱)이 Swift Dynamic Library를 제공해야만 하기 때문이다.
>
> 약 5MB 크기로, 그렇게 많은 부분을 차지하고 있진 않다. (IPA를 열면 swift standard libraries(.dylib)를 찾을 수 있음)<br/>
> 만약 Swift가 ABI stability를 지원하게 된다면, Swift Dynamic Library가 각 앱마다 번들되는 것이 아니라, (i/Mac 등) OS의 일부로 종속되게 된다. 즉, ABI는 모든 Swift 버전과 호환된다.
>
> APP1이 Swift 5.0을 사용하고, APP2가 Swift 5.2를 사용하더라도 각 앱마다 Swift가 번들되는 것이 아니라, OS에 포함된 Swift ABI를 사용하므로 dylib를 앱에 패키징할 필요가 없어진다.

<br/>

# [Module Stability]

## Keynote

module stability는 라이브러리의 진화를 지원한다. 클라이언트를 다시 컴파일 할 필요없이 라이브러리의 '새 버전'을 제공할 수 있다.

<br/>

## Compile Time 에서는?

ABI stability는 runtime에 Swift 버전을 mixing하는 것이다. 그럼 compile time에서는?

현재 Swift는 수동으로 작성된 헤더파일이 아니라 "MagicKit"이라는 framework와 같은 라이브러리 인터페이스를 표현하기 위해 SwiftModule이라는 불투명한(opaque) 아카이브 포맷을 사용한다.

SwiftModule 포맷 역시 현재 컴파일러 버전과 맞물려 있어, 다른 버전의 Swift로 "MagicKit"을 구축하면, 개발자는 MagicKit을 import할 수 없게된다. 즉, 앱 개발자와 라이브러리 작성자는 같은 버전의 컴파일러를 사용해야 한다는 의미인 것이다.
 
이러한 제한을 제거하기 위해, 라이브러리 작성자는 module stability라 불리는 기능을 구현해야 한다.

현재는 라이브러리가 변경되면, 해당 라이브러리를 사용하는 모든 앱을 다시 컴파일 해야한다. 이것의 장점은 컴파일러가 앱에서 사용하는 라이브러리의 정확한 버전을 알고 있기 때문에, 코드 크기를 줄이고, 앱을 더 빨리 실행할 수 있는 추가 가정을 할 수 있다는 것이다. 그러나 그런 가정은 다음 버전에서는 사실이 아닐 수 있다.

<br/>

* * *

<br/>

# [Set / Dictionary]

* 새로 생성된 Set / Dictionary 인스턴스마다 다른 hash seed를 사용

* 결과적으로 동등한 Set / Dictionary의 요소 순서는 이전 버전보다 훨씬 더 자주 다르게 됨

# [Hash]

* Cocoa Object의 일관성 없는 해싱을 방지하기 위해, NSObject의 hashValue 프로퍼티는 더이상 override 할 수 없음

* hashValue의 override는 Swift 4.2에서 deprecated 되었음

* hashing과 equlity는 함께 움직여야 함 (hash를 override했으면 isEqual도 override, 반대도 마찬가지)

~~~Swift

class Person: NSObject {
    let name: String

    init(name: String) {
        self.name = name
        super.init()
    }

    override func isEqual(_ other: Any?) -> Bool {
        guard let other = other as? Person else { return false }
        return other.name == self.name
    }

    override var hash: Int {
        var hasher = Hasher()
        hasher.combine(name)
        return hasher.finalize()
    }
}

~~~

# [Flatten nested optionals resulting from 'try?']

* Swift의 try? 구문은 중첩된(nested) Optional가 만들어질 여지가 많음

* 중첩된 Optional은 사용자가 추론하기 어려우며 따라서 피하려고 노력함

~~~Swift

// Swift 4.2
let r = try? habor.optionalBoat() // r is type of 'Boat??'
let x = try? foo?.makeBar() // x is type of 'Bar??'

/* 사용방법 */
// double if-let
if let optionalX = try? self.optionalThing(), let x = optionalX { /* Use X */ }

// parentheses to let 'as?' flatten
if let x = (try? somethingAsAny()) as? JournalEntry { /* User X */ }

// pattern matching
if case let x?? = try? optionalThing() { /* Use X */ }

~~~

* 위와 같이(특히 pattern matching) 중첩된 Optional은 정신 건강에 해롭다

* Swift 5.0 이상부터는 try?는 Optional Chaining을 미러링한다.
    * 결과 값이 Optional이 아니면 Optional로 감싸짐
    * 결과 값이 Optional이면 추가적인 Optional이 설정되지 않음

~~~Swift

// Swift 4: Int??
// Swift 5: Int?
let result = try? database?.countOfRows(matching: predicate)

// Swift 4: String??
// Swift 5: String?
let myString = try? String(data: someData, encoding: .utf8)

//
let dic = try? JSONSerialization.jsonObject(with: data) as? [String: Any]
~~~

# [Handling Future Enum Cases]

* 추후에 enum의 case가 추가될 것을 고려하여 **_@unknown_** 키워드를 만듦

~~~Swift

enum DJ {
    case et
    case kim
}

func printDJ(dj: DJ) {
    switch dj {
    case .et:
        print("this is et")
    case .kim:
        print("this is kim")
    @unkown default:
        print("??")
        /* 
            "default" or "case _"에만 적용가능 (catch-all cases하기 위해)
            새로운 케이스가 추가되면 warning을 통해 개발자에게 알려줌으로써 해결 유도
        */
    }
}

~~~

# [Enhancing String Literals Delimiters to Support Raw Text]

* String 안에 "와 같이 특수 문자 사용할 경우 # 키워드를 통해 개선

~~~Swift

// Before
let et = "ET : \"안녕하세요.\""

// Now
let et = #"ET : "안녕하세요.""#
print(#""본인"소개: \#(et)"#) // "본인"소개: "안녕하세요."

~~~

# [Introduce compactMap Values to Dictionary]

* Dictionary 버전의 compactMap

~~~Swift

let dic = ["a" : "1", "b": nil, "c": "3"]

//Before
let r1 = dic.filter { $0.value != nil }.mapValues { $0! }
let r2 = dic.reduce(into: [String: String]()) { (result, item) in result[item.key] = item.value }

//Now
let r3 = dic.compactMapValues { $0 }

~~~

~~~Swift

let dic: [String: String] = ["a": "1", "b": "2", "c": "three"]

//Before
let r1 = dic.mapValues(Int.init).filter { $0.value != nil }.mapValue { $0! }
let r2 = dic.reduce(into: [String: Int]()) { (result, item) in result[item.key] = Int(item.value) }

//Now
let r3 = dic.compactMapValues { Int($0) }

~~~

# [count(where:)]

~~~Swift

//Before
[1, 2, 3, -1, 2].filter({ $0 > 0 }).count

//Now
[1, 2, 3, -1, 2].count{ $0 > 0 }

~~~

<br/>

# [Character Properties]

* Character의 유용성과 프로그래밍 접근성을 높이기 위해 몇 가지 쿼리 추가 (isWhitespace, isNewline ...)

<br/>

<br/>

# [Support 'less than' operator in compilation conditions]

* if swift(>=4.2) '>=' 연산자만 허용 했었는데, '<'연산자도 허용

<br/>

<br/>

# [Adding isMultiple to BinaryInteger]

* isEven, isOdd, isMultiple를 BinaryInteger Protocol에 추가

* horizontal space 절약을 위함ㅋㅋ

<br/>

<br/>

# [Add Result to the Standard Library]

~~~Swift
public enum Result<Value> {
    case success(Value)
    case failure(Error)

    /// Returns `true` if the result is a success, `false` otherwise.
    public var isSuccess: Bool {
        switch self {
        case .success:
            return true
        case .failure:
            return false
    }
    ...

~~~

* 위 코드는 Alamofire의 Result.swift 이와 흡사한 Result 타입이 Swift Library에 추가되었음

~~~Swift
/// A value that represents either a success or a failure, including an
/// associated value in each case.

public enum Result<Success, Failure> where Failure : Error {

    /// A success, storing a `Success` value.
    case success(Success)

    /// A failure, storing a `Failure` value.
    case failure(Failure)
}


/// 이런 방식으로 활용 가능
URLSession.shared.dataTask(with: url) { (result: Result<(response: URLResponse, data: data), Error>) in
    switch result {
    case let .success(success):
        handleResponse(success.response, data: success.data)
    case let .error(error):
        handleError(error)
    }
}
~~~

<br/>

# [Synthesize default values for the member wise initializer]

* 현재 class는 default initializer를 제공하는 것 처럼, 프로퍼티가 옵셔널 혹은 default값을 가지고 있을 경우 이를 제외한 initializer를 제공


~~~Swift

struct Person {
    var name: String = "ET"
    var age: Int
}

let et = Person(age: 100)

~~~

<br/>

# [Static and class subscript]

* static subscript, class subscript를 허용

~~~Swift

struct TimesTable {
    static var multiplier: Int = 3
    static subscript(index: Int) -> Int {
        return TimesTable.multiplier * index
    }
}

let threeTimesTable = TimesTable()
print("size times three is \(TimesTable[6])")
// Prints "size times three is 18"

~~~

# [Implicit returns from single-expression functions]

* computed property의 경우 대부분 single-expression인데, 이 경우 return 생략 가능

~~~Swift

struct Music {
    var name: String { "Stay" }
}

~~~

# [Matching optional enums against non-optional values]

~~~Swift

enum Book {
    case fiction, magazine, essay
}

let book: Book? = .fiction

switch book {
case .fiction: ()
case .magazine:()
case .essay   :()    
}

/* 
Compile Error!
Enum case 'fiction' not found in type 'Book?'
Enum case 'magazine' not found in type 'Book?'
Enum case 'essay' not found in type 'Book?'
*/

//Before
switch book { // or forced unwrapping
case .fiction?: ()
case .magazine?:()
case .essay?:   ()
case .none:      ()
}

//Now
switch book {
case .fiction: ()
case .magazine:()
case .essay:   ()
case .none:    ()
}

~~~

# [Opaque Result Types]

* function에 정확한 return type을 지정하는 대신, 준수하는 protocol을 선언하여 concrete return type을 숨길 수 있음 (some)

~~~Swift

struct ContentView: View {
    var body: some View { // View는 Protocol
        Text("Hello world")
    }
}

~~~

# [Property wrapper]

* 반복적으로 나타나는 property 구현 패턴에 대한 집합을 컴파일러에 하드코딩하는 대신, 이러한 패턴을 라이브러리로 정의할 수 있는 일반적인 메커니즘을 제공하는 것

* @키워드를 사용하며, SwiftUI에서 @State, @Binding, @EnvironmentObject 등의 많은 Property wrapper를 사용하는 것으로 보아 앞으로는 @키워드로 가득찬 Swift가 될 것이라고 생각됨

* 언제 사용할까? (추천 목록?)
    1. Constraining Values : 제약 값
    2. Transforming Values on Property Assignment : 속성 할당과 변환
    3. Changing Synthesized Equality and Comparison Semantics : 합성 동등 및 비교 의미 변경
    4. Auditing Property Access : 속성 접근 감시

## Constraining Values

~~~Swift

@propertyWrapper
struct Clamping<Value: Comparable> {
    var value: Value
    let range: ClosedRange<Value>

    init(initialValue value: Value, _ range: ClosedRange<Value> {
        precondition(range.contains(value))
        self.value = value
        self.range = range
    }

    var wrappedValue: Value {
        get { value }
        set { value = min(max(range.lowerCount, newValue), range.upperBound) }
    }
}

~~~

* 값을 규제함으로써 보장할 수 있다.

* Related Ideas
    1. 양수, 음수가 아닌 정수임을 보장하는 @Positive / @NonNegative
    2. 숫자 값이 0이 아님을 보장하는 @NonZero
    3. 할당할 수 있는 값을 제한하는 @Validated 또는 @Whitelisted / @Blacklisted

## Transforming Values on Property Assignment

* 문자열 공백 처리 등과 같은 변환

~~~Swift

import Foundation

URL(string: " https://nshipster.com") // nil (!)
ISO0860DateFormatter().date(from: " 2019-06-24") // nil (!)
let words = " Hello, world".components(separatedBy: .whitespaces)
words.count // 3 (!)


// 생각해볼 수 있는 접근 방법 1) willSet
struct Post {
    var title: String {
        willSet {
            title = newValue.trimmingCharacters(in: .whitespacesAndNewlines)
            /* 이미 사용 중인 값을 변경하는 데에는 사용할 수 없음 */
        }
    }
}

// 생각해볼 수 있는 접근 방법 2) didSet
struct Post {
    var title: String {
        didSet {
            self.title = title.trimmingCharacters(in: .whitespacesAndNewlines)
            /* 초기화 시점엔 호출되지 않음... */
            /* + didSet에서 프로퍼티 설정해도 콜백이 다시 호출되지 않은 무한루프 걱정하지 않아도 됨 */
        }
    }
}

// 적합한 해결방법 : propertyWrapper

@propertyWrapper
struct Trimmed {
    private(set) var value: String = ""

    var wrappedValue: String {
        get { value }
        set { value = newValue.trimmeingCharacters(in: .whitespacesAndNewlines) }
    }

    init(initialValue: String) {
        self.wrappedValue = initialValue
    }
}

struct Post {
    @Trimmed var title: String
}       

let quine = Post(title: " Swift Property Wrappers ")
quine.title // "Swift Property Wrappers" (no leading or tailing spaces)

quine.title = " @propertyWrapper "
quine.title // "@propertyWrapper" (still no leading or tailing spaces)

~~~

* Related Ideas
    1. 문자열에 ICU transforms을 적용하는 @Transformed
    2. 사용자 정의 normalization form을 제공하는 @Normalized
    3. 가장 가까운 1/2지점까지 반올림 처럼 정밀한 중간값을 추적하는 @Quantized / @Rounded / @Trancated

## Changing Synthesized Equality and Comparison Semantics

**_f.e 대소문자를 구별하지 않는 문자열 비교처럼 다른 equality semantics를 원할 경우_**

* 기존 방안
    1. 항상 lowercased()의 결과를 이용해서 비교하는 방법. (이런 수동 작업은 버그를 만들 가능성이 큼)
    2. CaseInsensitive처럼 새로운 타입을 정의하고 문자열 값을 래핑하는 방법. (하지만 기능적인 추가 작업이 많이 들어감)
    3. custom comparator를 만드는 방법. (== 연산자보다 명확한 것은 없음.)

* propertyWrapper를 사용하여 매력적으로 해결하기

~~~Swift

@propertyWrapper
struct CaseInsensitive<Value: StringProtocol> {
    var wrappedValue: Value
}

extension CaseInsensitive: Comparable {
    private func compare(_ other: CaseInsensitive) -> ComparisonResult {
        return wrappedValue.caseInsensitiveCompare(other.wrappedValue)
    }

    static func == (lhs: CaseInsensitive, rhs: CaseInsensitive) -> Bool {
        return lhs.compare(rhs) == .orderedSame
    }

    static func < (lhs: CaseInsensitive, rhs: CaseInsensitive) -> Bool {
        return lhs.compare(rhs) == .orderedAscending
    }

    static func > (lhs: CaseInsensitive, rhs: CaseInsensitive) -> Bool {
        return lhs.compare(rhs) == .orderedDescending
    }
}

let hello: String = "hello"
let HELLO: String = "HELLO"

hello == HELLO // false
CaseInsensitive(wrappedValue: hello) == CaseInsensitive(wrappedValue: HELLO) // true

struct Account: Equatable {
    @CaseInsensitive var name: String
    
    init(name: String) {
        $name = CaseInsensitive(wrappedValue: name)
    }
}

var johnny = Account(name: "johnny")
let JOHNNY = Account(name: "JOHNNY")
let jane = Account(name: "Jane")

johnny == JOHNNY // true
johnny == Jane // false

johnny.name == JOHNNY.name // false

johnny.name = "Johnny"
johnny.name // Johnny


/*

Account 객체는 name 프로퍼티를 대소문자를 구분하지 않는 비교를 통해 동일성 검사.
name 프로퍼티를 가져오거나 설정하려고 하면 진정한 의미의 String이 됨
Swift4 이후 컴파일러는 특정 타입의 모든 저장 프로퍼티가 Equatable을 따르고, 해당 타입 또한 Equatable를 선언하면 그 탕비에 대해선 자동으로 Equatable를 준수하도록 해줌.

// Synthesized by Swift Compiler
extension Account: Equatable {
    static func == (lhs: Account, rhs: Account) -> Bool {
        lhs.$name == rhs.$name
    }
}

*/

~~~

* Related Ideas
    1. "①"과 "1" 처럼 래핑된 문자열을 동일한 것으로 간주하는 @CompatibilityEquivalence
    2. 부동소수점 타입에 대한 equality semantic을 정제하는 @Approximate
    3. 카드놀이의 .ace를 상황에 따라 가장 높거나 가장 낮은 카드로 취급하는 것처럼 엄격한 순서를 정의하는 기능을 하는 @Ranked


## Auditing Property Access

* 누가 언제 어떤 기록에 접근할 수 있는지와 같은 특정 동작을 규정하거나 시간에 따른 form의 변경 사항을 규정하는 것이 비즈니스 요구사항일 수 있음

* 일반적으로 앱에서 수행하는 동작은 아님. 대부분의 비즈니스 로직은 서버에 정의되어있고, 대부분 그게 맞다고 생각함. 하지만 이 경우는 property wrapper라는 안경을 끼고 봤을 때, 매력적인 use case가 될 수 있음

~~~Swift

@propertyWrapper
struct Versioned<Value> {
    private var value: Value
    private(set) var timestampedValues: [(Date, Value)] = []

    var wrappedValue: Value {
        get { value }
        set {
            defer { timestampedValues.append((Date(), value)) }
            value = newValue
        }
    }

    init(initialValue value: Value) {
        self.wrappedValue = value
    }
}

class ExpenseReport {
    enum State { case submitted, received, approved, denied }
    
    @Versioned var state: State = .submitted
}

/*
가상의 ExpenseReport 클래스는 문서 처리에 대한 상태 변경을 추적하기 위해 @Versioned으로 선언된 state를 감싸고 있음
*/   

~~~

* Related Ideas
    1. 값을 읽거나 쓸 때마다 시간을 기록하는 @Audited
    2. 값을 읽을 때마다 설정된 숫자값을 나누는 @Decaying


## Limitations

**< Properties can't Participate in Error Handling // 프로퍼티는 에러 핸들링하기 적합하지 않음 >** 

속성에는 getter / setter가 모두 있으므로 오류처리를 추가할 경우, 예외적인 상황에 대해 고려할 때 올바른 설계가 무엇인지 완전히 알 수 없음.

해결법...
1. 조용히 무시하기...
2. fatalError()로 표기...

> f.e. @Versioned 프로퍼티 래퍼를 확장해서, 이전에 denied 였던 적이 있다면, 후에 .approved 상태 될 수 없도록 하고 싶다면, 가장 좋은 방법은 fatalError()를 쓰는 방법인데, 이는 앱에 적합하지 않음.

~~~Swift

class ExpenseReport {
    @Versioned var state: State = .submitted {
        willSet {
            if newValue == .approved, $state.timestampedValues.map { $0.1 }.contains(.denied) {
                fatalError("J'Accuse!")
            }
        }
    }
}

var tripExpenses = ExpenseReport()
tripExpenses.state = .denied
tripExpenses.state = .approved // Fatal error: "J'Accuse!"

~~~

<br/>

**< Wrapped Properties Can't Be Aliased // Wrapped Property는 별칭(aliased)으로 사용할 수 없음 >**

~~~Swift

typealias UnitInterval = Clamping(0...1) // X

let UnitInterval = Clamping(0...1)
struct Solution { @UnitInterval var pH: Double } // X

~~~

* 많은 코드 복제를 일으킬 여지가 있음 (잘못된 추상화를 피하기 위해 어느 정도는 감수할 수 있음...)

<br/>

**< Property Wrappers Are Difficult To Compose // 구성하기 까다로움 >**

* Property Wrapper의 조합은 상호적인 동작이 아니라 선언하는 순서에 따라 동작의 차이를 보임.

<br/>

**< Property Wrappers Aren't First-Class Dependent Types //종속 유형이 아님 >**

* 종속 타입은 값에 따라 타입이 결정되는 것

> f.e. 후자가 전자에 비해 큰 정수 쌍, 소수를 가진 배열 = 값에 따라 타입 정의가 달라지므로 종속 타입

* Swift가 종속 유형에 대한 자원이 부족한 것은 이러한 보증이 런타임에 시행되어야 한다는 것을 의미.

> f.e. Property Wrapper를 사용해서 값이 가능한 제약조건이 있는 새로운 타입을 정의할 수 없음

~~~Swift

typealias pH = @Clamping(0...14) Double // X

~~~

> Property Wrapper를 사용해서 Collection의 Key 또는 Value를 설정할 수 없음

~~~Swift

enum HTTP {
    struct Request {
        var headers: [@CaseInsensitive String: String] // X
    }
}

~~~

<br/>

**< Property Wrappers Further Complicate Swift >**

* Swift는 Objective-C보다 훨씬 더 복잡한 언어

* Swift에서 @prefix의 폭증(Swift 4: @dynamicMemberLookup, @dynamicCallable, Swift for Tensorflow: @differentiable, @memberwise ...)으로 인해 Swift API 문서만으로 이해하기가 점점 더 어려워지고 있음

<br/>

# 참고

[https://zeddios.tistory.com/650](https://zeddios.tistory.com/650)

[https://zeddios.tistory.com/680?category=685736](https://zeddios.tistory.com/680?category=685736)

[https://zeddios.tistory.com/771](https://zeddios.tistory.com/771)

[https://github.com/apple/swift-evolution/blob/master/proposals/0230-flatten-optional-try.md](https://github.com/apple/swift-evolution/blob/master/proposals/0230-flatten-optional-try.md)


[https://nshipster.com/propertywrapper/#auditing-property-access](https://nshipster.com/propertywrapper/#auditing-property-access)

[https://developer.apple.com/videos/play/wwdc2019/402/](https://developer.apple.com/videos/play/wwdc2019/402/)