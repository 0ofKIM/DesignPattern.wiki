# 정의
알고리즘군을 정의하고 각각을 캡슐화하여 교환해서 사용할 수 있다.
Strategy Pattern을 활용하면 알고리즘을 사용하는 클라이언트와는 독립적으로 알고리즘을 변경할 수 있다.

<br><br><br>

# UML 다이어그램
![Strategy 3단계](https://user-images.githubusercontent.com/52947210/165248063-41fe1799-15fb-4e53-9cd8-91cc22328349.png)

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