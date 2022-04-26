# 정의
알고리즘군을 정의하고 각각을 캡슐화하여 교환해서 사용할 수 있다.
Strategy Pattern을 활용하면 알고리즘을 사용하는 클라이언트와는 독립적으로 알고리즘을 변경할 수 있다.

<br><br><br>

# UML 다이어그램
![Strategy 3단계](https://user-images.githubusercontent.com/52947210/165248063-41fe1799-15fb-4e53-9cd8-91cc22328349.png)

<br><br><br>

# 장/단점
### [장점]
* 요구사항이 변경되었을 때 기존의 코드를 변경하지 않아도 된다.
* 새로운 전략에 대해서는 새로운 클래스를 통해 관리하기 때문에 OCP의 원칙을 준수할 수 있는 패턴이다.

### [단점]
* 클라이언트가 사용할 객체를 직접 결정해야 하기 때문에 많은 알고리즘에 대한 성능과 효율을 알고 있어야 하고 서로 간의 차이를 알아야하는데, 직접 만든 것이 아니라면 부담스러울 수 있다.

<br><br><br>

# 예시 (Swift)
```swift
//MARK: 나는 행동
protocol FlyBehavior {
    func fly()
}

class FlyWithWings: FlyBehavior {
    func fly() {
        print("난다")
    }
}

class FlyNoWay: FlyBehavior {
    func fly() {
        print("날수 없음")
    }
}

//MARK: 우는 행동
protocol QuackBehavior {
    func quack()
}

class Quack: QuackBehavior {
    func quack() {
        print("꽥꽥")
    }
}

class Squeak: QuackBehavior {
    func quack() {
        print("삑삑")
    }
}

class MuteQuack: QuackBehavior {
    func quack() {
        print("소리 못 냄")
    }
}

//MARK: 오리
protocol DuckProtocol {
    func display()
}

class Duck {
    var flyBehavior: FlyBehavior?
    var quackBehavior: QuackBehavior?

    func performFly() {
        flyBehavior?.fly()
    }

    func performQuack() {
        quackBehavior?.quack()
    }

    func setFlyBehavior(flyBehavior: FlyBehavior) {
        self.flyBehavior = flyBehavior
    }

    func setQuackBehavior(quackBehavior: QuackBehavior) {
        self.quackBehavior = quackBehavior
    }

    func swim() {
        print("모든 오리는 물에 뜹니다. 가짜 오리도 뜹니다.")
    }
}

class MallardDuck: Duck, DuckProtocol {
    override init() {
        super.init()

        flyBehavior = FlyWithWings()
        quackBehavior = Quack()
    }

    func display() {
        print("저는 물오리 입니다.")
    }
}

class RedheadDuck: Duck, DuckProtocol {
    override init() {
        super.init()

        flyBehavior = FlyWithWings()
        quackBehavior = Quack()
    }

    func display() {
        print("저는 붉은머리 오리 입니다.")
    }
}

class RubberDuck: Duck, DuckProtocol {
    override init() {
        super.init()

        flyBehavior = FlyWithWings()
        quackBehavior = Quack()
    }

    func display() {
        print("저는 고무 오리 입니다.")
    }
}
```