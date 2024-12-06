## Composition

> Composition is a form of relation between two classes. Typically defined as a _"has-a"_ relationship. This class relationship is often used when regarding ownership.

```
class Engine {
private:
    std::string type;

public:
    Engine(const std::string& engineType) : type(engineType) {}

    void start() const {
        std::cout << "Engine (" << type << ") is starting..." << std::endl;
    }
};

// Wheel class
class Wheel {
private:
    int size;

public:
    Wheel(int wheelSize) : size(wheelSize) {}

    void rotate() const {
        std::cout << "Wheel of size " << size << " inches is rotating..." << std::endl;
    }
};

// Car class that uses composition
class Car {
private:
    Engine engine; // Car has an Engine
    Wheel wheels[4]; // Car has 4 Wheels

public:
    Car(const std::string& engineType, int wheelSize)
        : engine(engineType), wheels{Wheel(wheelSize), Wheel(wheelSize), Wheel(wheelSize), Wheel(wheelSize)} {}

    void start() const {
        engine.start();
        for (const auto& wheel : wheels) {
            wheel.rotate();
        }
    }
};
```