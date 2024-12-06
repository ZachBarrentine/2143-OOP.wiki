## File I/O in OOP

>File Input/Output is the process of handling data from a pre-existing file (the input) and then writing data to a separate file (the output). This process, in C++, utilizes the package _fstream_.

```

class FileManager {
private:
    std::string fileName;

public:
    // Constructor to initialize the file name
    FileManager(const std::string& file) : fileName(file) {}

    // Method to write data to the file
    void writeToFile(const std::string& content) {
        std::ofstream outFile(fileName, std::ios::app); // Open in append mode
        if (!outFile) {
            std::cerr << "Error: Could not open the file for writing." << std::endl;
            return;
        }
        outFile << content << std::endl;
        std::cout << "Data written to file successfully." << std::endl;
        outFile.close();
    }

    // Method to read data from the file
    void readFromFile() const {
        std::ifstream inFile(fileName);
        if (!inFile) {
            std::cerr << "Error: Could not open the file for reading." << std::endl;
            return;
        }

        std::string line;
        std::cout << "Reading data from file:" << std::endl;
        while (std::getline(inFile, line)) {
            std::cout << line << std::endl;
        }
        inFile.close();
    }
};

int main() {
    // Create a FileManager object
    FileManager fileManager("example.txt");

    // Write data to the file
    fileManager.writeToFile("Hello, this is a test file.");
    fileManager.writeToFile("This file demonstrates file I/O in OOP.");

    // Read data from the file
    fileManager.readFromFile();

    return 0;
}
```