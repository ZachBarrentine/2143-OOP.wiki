## Collections

> A Collection is a structure for grouping and storing multiple members. (EX: Maps, Vectors).

## Iterators

> An Iterator is a structure that allows for traversal through a Collection. (EX: Map Iterator, Vector Iterator).

```
int main() {
    // 1. Using a vector collection
    std::vector<int> numbers = {10, 20, 30, 40, 50};

    // Access elements using an iterator
    std::cout << "Elements in the vector:\n";
    for (std::vector<int>::iterator it = numbers.begin(); it != numbers.end(); ++it) {
        std::cout << *it << " "; // Dereferencing the iterator to access the value
    }
    std::cout << std::endl;

    // Access elements using a range-based for loop (C++11+)
    std::cout << "Using range-based for loop:\n";
    for (int num : numbers) {
        std::cout << num << " ";
    }
    std::cout << std::endl;

    // 2. Using a map collection
    std::map<std::string, int> ageMap;
    ageMap["Alice"] = 25;
    ageMap["Bob"] = 30;
    ageMap["Charlie"] = 35;

    // Access elements using an iterator
    std::cout << "\nElements in the map:\n";
    for (std::map<std::string, int>::iterator it = ageMap.begin(); it != ageMap.end(); ++it) {
        std::cout << it->first << " -> " << it->second << std::endl; // Access key-value pairs
    }

    // Access elements using a range-based for loop (C++11+)
    std::cout << "\nUsing range-based for loop:\n";
    for (const auto& pair : ageMap) {
        std::cout << pair.first << " -> " << pair.second << std::endl;
    }

    return 0;
}
```