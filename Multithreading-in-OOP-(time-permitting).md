## Multithreading in OOP

> Multithreading is the allowance of a program to run concurrent code, improving performance and feedback within applications. It allows for methods and objects to execute alongside each other, increasing efficiency.

```
class Task {
public:
    // Function that will be executed by the thread
    void operator()(int taskID) {
        std::cout << "Task " << taskID << " started." << std::endl;
        
        // Simulating work (sleeping for a short time)
        std::this_thread::sleep_for(std::chrono::seconds(2));

        std::cout << "Task " << taskID << " completed." << std::endl;
    }
};

class ThreadManager {
private:
    std::vector<std::thread> threads;

public:
    // Function to launch multiple threads
    void startTasks(int numTasks) {
        Task task;  // Create an instance of the task

        for (int i = 0; i < numTasks; ++i) {
            // Launch each task in a new thread
            threads.push_back(std::thread(task, i+1));
        }
    }

    // Wait for all threads to finish
    void joinAll() {
        for (auto& t : threads) {
            if (t.joinable()) {
                t.join();  // Wait for the thread to finish
            }
        }
    }
};

int main() {
    ThreadManager manager;

    std::cout << "Starting 5 tasks in parallel..." << std::endl;

    // Start 5 tasks (threads)
    manager.startTasks(5);

    // Wait for all tasks to finish
    manager.joinAll();

    std::cout << "All tasks completed." << std::endl;

    return 0;
}
```