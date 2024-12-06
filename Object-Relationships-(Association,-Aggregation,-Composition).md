## Object Relationships

> Object Relationships are manners of how different classes interact with each other. Some significant examples of Object Relationships are association, aggregation, and composition.

### Association

> Association is a linking relationship between an object and another object or multiple objects. This connection is best attributed to a "uses-a" terminology.

### Aggregation

> Aggregation is a form of association that is similar to inheritance in that it contains a "has-a" relationship, referring to ownership.

### Composition

> Composition is a form of aggregation, however in an "is-a" relationship. It refers to possession or a working-alongside between two classes.

```

// Association Example: A Person has a relationship with a Book (loose association)
class Book {
public:
    Book(const std::string& title) : title(title) {}

    void displayTitle() const {
        std::cout << "Book Title: " << title << std::endl;
    }

private:
    std::string title;
};

class Person {
public:
    Person(const std::string& name) : name(name) {}

    // Association: Person can have a reference to a Book, but it's not required
    void setFavoriteBook(Book* book) {
        favoriteBook = book;
    }

    void showFavoriteBook() const {
        if (favoriteBook) {
            std::cout << name << "'s favorite book is: ";
            favoriteBook->displayTitle();
        } else {
            std::cout << name << " has no favorite book." << std::endl;
        }
    }

private:
    std::string name;
    Book* favoriteBook = nullptr;  // Association (loose connection with Book)
};

// Aggregation Example: A Library "contains" Books, but Books can exist independently
class Library {
public:
    void addBook(Book* book) {
        books.push_back(book);
    }

    void showBooks() const {
        std::cout << "Library Books: " << std::endl;
        for (const auto& book : books) {
            book->displayTitle();
        }
    }

private:
    std::vector<Book*> books;  // Aggregation (Books exist independently of Library)
};

// Composition Example: A Car "owns" an Engine, and Engine cannot exist without the Car
class Engine {
public:
    Engine() {
        std::cout << "Engine created." << std::endl;
    }

    void start() const {
        std::cout << "Engine started." << std::endl;
    }

    ~Engine() {
        std::cout << "Engine destroyed." << std::endl;
    }
};

class Car {
public:
    Car() {
        engine = new Engine();  // Composition (Car owns Engine)
    }

    void start() const {
        engine->start();
    }

    ~Car() {
        delete engine;  // Car is responsible for deleting the Engine
    }

private:
    Engine* engine;  // Composition (Engine is part of Car and cannot exist independently)
};

int main() {
    // Association: A Person can have a favorite Book, but Book can exist independently
    Book book1("The Great Gatsby");
    Person person1("John");
    person1.setFavoriteBook(&book1);
    person1.showFavoriteBook();

    // Aggregation: A Library contains Books, but Books can exist independently
    Library library;
    library.addBook(&book1);
    library.showBooks();

    // Composition: A Car contains an Engine, and Engine cannot exist without the Car
    Car car1;
    car1.start();

    return 0;
}
```