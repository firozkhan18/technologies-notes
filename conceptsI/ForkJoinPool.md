# ForkJoinPool in Java – Complete Guide with Programs (Beginner to Advanced)

`ForkJoinPool` is an important Java concurrency framework used to execute tasks in parallel by dividing a large task into smaller subtasks and combining their results.

It is particularly useful for:

- Parallel processing of large arrays.
- Recursive calculations.
- Large data processing.
- Divide-and-conquer algorithms.
- Parallel sorting and searching.
- CPU-intensive operations.

Let's understand it from the basics, with complete Java programs and real-world examples.

# 1. What is ForkJoinPool?

`ForkJoinPool` is a specialized thread pool introduced in Java 7 as part of the `java.util.concurrent` package.

It follows the Divide and Conquer approach.

The basic idea is:

1. Fork: Divide a big task into smaller tasks.
2. Execute: Execute smaller tasks concurrently.
3. Join: Combine the results of smaller tasks.

Java Fork/Join Framework - Work-stealing ForkJoinPool

[logicbig.com](<https://www.logicbig.com/tutorials/core-java-tutorial/java-multi-threading/fork-and-join.html?utm_source=chatgpt.com>)

### Real-life example

Suppose you need to calculate the sum of 1 million numbers.

Instead of calculating everything sequentially:

text

```text
1, 2, 3, 4, 5, ... 1,000,000
```

ForkJoinPool divides the work:

text

```text
                 Sum of 1 Million Numbers
                           |
                  -------------------
                  |                 |
              First Half         Second Half
                  |                 |
              ---------         ---------
              |       |         |       |
             1-250K 250K-500K 500K-750K 750K-1M
              |       |         |       |
              ---------         ---------
                  |                 |
                Result            Result
                  |                 |
                  -------+---------
                         |
                    Final Sum
```

Each smaller task can execute on a different worker thread.

# 2. Important classes and interfaces

ForkJoinPool mainly uses these classes:

| Class | Purpose |
| --- | --- |
| `ForkJoinPool` | Manages worker threads |
| `ForkJoinTask` | Base class for fork/join tasks |
| `RecursiveTask` | Task that returns a result |
| `RecursiveAction` | Task that does not return a result |
| `ForkJoinWorkerThread` | Worker thread used by the pool |

Two important task types:

### A. RecursiveTask

Use it when your task needs to return a result.

Example:

- Calculate sum.
- Calculate factorial-like recursive results.
- Find maximum number.
- Search for an element.

### B. RecursiveAction

Use it when your task does not need to return a result.

Example:

- Update array elements.
- Modify records.
- Process files.
- Perform operations on data.

# 3. First complete program – Simple ForkJoinPool

Let's create a basic program to understand how ForkJoinPool works.

Example:

java

```java
import java.util.concurrent.*;

public class ForkJoinExample {

    public static void main(String[] args) {

        ForkJoinPool pool = new ForkJoinPool();

        pool.submit(() -> {
            System.out.println(
                "Running inside ForkJoinPool: "
                + Thread.currentThread().getName()
            );
        });

        pool.shutdown();
    }
}
```

Possible output:

text

```text
Running inside ForkJoinPool: ForkJoinPool-1-worker-1
```

### Explanation

- `new ForkJoinPool()` creates a pool.
- `submit()` submits a task to the pool.
- `Thread.currentThread().getName()` prints the executing thread.
- `shutdown()` stops accepting new tasks and allows submitted tasks to finish.

Note: In production code, use `join()` or `get()` when you need to wait for a submitted task's result.

# 4. Complete program – RecursiveTask (Sum of Array)

This is the most important example for understanding ForkJoinPool.

Requirement: Calculate the sum of an array containing 1 to 10.

We will divide the array into smaller parts until each task contains only a few elements.

Important interview example### Complete Java program

java

```java

import java.util.concurrent.*;

class SumTask extends RecursiveTask<Integer> {

    private int[] arr;
    private int start;
    private int end;

    private static final int THRESHOLD = 2;

    public SumTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        // Base condition
        if (end - start <= THRESHOLD) {

            int sum = 0;

            for (int i = start; i < end; i++) {
                sum += arr[i];
            }

            System.out.println(
                Thread.currentThread().getName()
                + " calculated: " + sum
            );

            return sum;
        }

        // Divide the task
        int mid = (start + end) / 2;

        SumTask leftTask =
            new SumTask(arr, start, mid);

        SumTask rightTask =
            new SumTask(arr, mid, end);

        // Execute subtasks
        leftTask.fork();

        // Execute one task directly
        int rightResult = rightTask.compute();

        // Wait for left task
        int leftResult = leftTask.join();

        return leftResult + rightResult;
    }
}

public class ForkJoinDemo {

    public static void main(String[] args) {

        int[] arr = {
            1, 2, 3, 4, 5,
            6, 7, 8, 9, 10
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        SumTask task =
            new SumTask(arr, 0, arr.length);

        int result = pool.invoke(task);

        System.out.println("Final Sum: " + result);

        pool.shutdown();
    }
}
```

Output (thread names and execution order may vary):

text

```text
ForkJoinPool-1-worker-1 calculated: 3
ForkJoinPool-1-worker-2 calculated: 5
ForkJoinPool-1-worker-3 calculated: 7
ForkJoinPool-1-worker-1 calculated: 11
ForkJoinPool-1-worker-2 calculated: 15
ForkJoinPool-1-worker-3 calculated: 19
Final Sum: 55
```

### Understand the code deeply

Step 1: Extend RecursiveTask

java

```java
class SumTask extends RecursiveTask<Integer>
```

Why `Integer`?

Because our task returns an integer result.

Step 2: Define the threshold

java

```java
private static final int THRESHOLD = 2;
```

This means each task processes at most two elements before stopping recursion.

Step 3: Base condition

java

```java
if (end - start <= THRESHOLD)
```

If the task is small enough, calculate the sum directly.

Step 4: Divide the task

java

```java
int mid = (start + end) / 2;
```

Split the array into two parts.

Step 5: Fork

java

```java
leftTask.fork();
```

Submit the left task for asynchronous execution.

Step 6: Compute

java

```java
int rightResult = rightTask.compute();
```

Execute the right task directly in the current worker thread.

Step 7: Join

java

```java
int leftResult = leftTask.join();
```

Wait for the left task and obtain its result.

Step 8: Combine

java

```java
return leftResult + rightResult;
```

Combine both results.

# 5. Understand fork(), join(), and compute()

These three methods are the heart of ForkJoinPool.

| Method | Meaning |
| --- | --- |
| `fork()` | Schedules a task asynchronously |
| `join()` | Waits for task completion and gets its result |
| `compute()` | Performs the actual task computation |

Let's understand with an example.

java

```java
leftTask.fork();

int right = rightTask.compute();

int left = leftTask.join();

return left + right;
```

Execution flow:

Main task

Divide into two subtasks

Left task

fork()Scheduled asynchronously

Right task

compute()Executed directly

join()

Wait for left task's result

Combine results

Return final result

Important: `fork()` does not guarantee a new thread for every task. ForkJoinPool reuses worker threads.

# 6. RecursiveAction – Task without return value

Now let's understand `RecursiveAction`.

Requirement: Multiply every element of an array by 2.

### Complete program

java

```java

import java.util.concurrent.*;

class MultiplyTask extends RecursiveAction {

    private int[] arr;
    private int start;
    private int end;

    private static final int THRESHOLD = 2;

    public MultiplyTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected void compute() {

        if (end - start <= THRESHOLD) {

            for (int i = start; i < end; i++) {
                arr[i] = arr[i] * 2;
            }

            return;
        }

        int mid = (start + end) / 2;

        MultiplyTask left =
            new MultiplyTask(arr, start, mid);

        MultiplyTask right =
            new MultiplyTask(arr, mid, end);

        invokeAll(left, right);
    }
}

public class RecursiveActionDemo {

    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5, 6, 7, 8};

        ForkJoinPool pool = new ForkJoinPool(4);

        MultiplyTask task =
            new MultiplyTask(arr, 0, arr.length);

        pool.invoke(task);

        System.out.println(
            "Updated Array: " + Arrays.toString(arr)
        );

        pool.shutdown();
    }
}
```

Add this missing import at the top:

java

```java
import java.util.Arrays;
```

Output:

text

```text
Updated Array: [2, 4, 6, 8, 10, 12, 14, 16]
```

### Difference between RecursiveTask and RecursiveAction

| RecursiveTask | RecursiveAction |
| --- | --- |
| Returns a result | Does not return a result |
| Extends RecursiveTask | Extends RecursiveAction |
| `compute()` returns a value | `compute()` returns void |
| Example: Sum | Example: Update array |

# 7. What is Work Stealing?

This is one of the most important concepts in ForkJoinPool.

Suppose there are four worker threads:

- Worker 1 has 10 tasks.
- Worker 2 has 2 tasks.
- Worker 3 has 0 tasks.
- Worker 4 has 1 task.

Worker 3 has no work.

Instead of remaining idle, it can steal tasks from another worker's queue.

Discover how ForkJoinPool powers Java's high-performance parallel processing - DEV Community

[dev.to](<https://dev.to/headf1rst/discover-how-forkjoinpool-powers-javas-high-performance-parallel-processing-3pn7?utm_source=chatgpt.com>)

This mechanism is called Work Stealing.

### How does it work?

1. Each worker thread maintains its own task queue.
2. A worker executes its own tasks.
3. If it becomes idle, it attempts to steal tasks from another worker.
4. This helps balance the workload.

Why is this useful?

Because some tasks finish quickly while others take longer.

Work stealing helps keep worker threads busy.

# 8. ForkJoinPool vs ExecutorService

This is a common Java interview question.

| Feature | ExecutorService | ForkJoinPool |
| --- | --- | --- |
| Main purpose | Execute submitted tasks | Execute divide-and-conquer tasks |
| Task structure | Usually independent | Usually recursive |
| Work stealing | Not its standard model | Yes |
| Task types | Runnable, Callable | RecursiveTask, RecursiveAction |
| Best use | Independent background tasks | CPU-intensive recursive tasks |

Example:

ExecutorService:

java

```java
ExecutorService executor =
    Executors.newFixedThreadPool(4);

executor.submit(() -> {
    System.out.println("Task executed");
});

executor.shutdown();
```

ForkJoinPool:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);

pool.submit(() -> {
    System.out.println("Task executed");
});

pool.shutdown();
```

Both execute tasks concurrently, but ForkJoinPool is designed specifically to handle workloads that can be recursively subdivided.

# 9. Parallel Stream internally uses ForkJoinPool

Java parallel streams are another important application.

Example:

java

```java
import java.util.*;
import java.util.stream.*;

public class ParallelStreamDemo {

    public static void main(String[] args) {

        List<Integer> numbers =
            IntStream.rangeClosed(1, 10)
                     .boxed()
                     .toList();

        int sum = numbers.parallelStream()
            .mapToInt(n -> {
                System.out.println(
                    n + " executed by "
                    + Thread.currentThread().getName()
                );

                return n;
            })
            .sum();

        System.out.println("Sum: " + sum);
    }
}
```

The parallel stream implementation commonly uses the common ForkJoinPool.

You may see output like:

text

```text
7 executed by ForkJoinPool.commonPool-worker-1
3 executed by ForkJoinPool.commonPool-worker-2
1 executed by main
...
Sum: 55
```

Notice that `main` can also participate in parallel stream execution.

# 10. Common ForkJoinPool vs Custom ForkJoinPool

Java provides a common ForkJoinPool.

java

```java
ForkJoinPool.commonPool()
```

It is shared by many parallel operations, including parallel streams.

You can also create your own pool:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);
```

| Common pool | Custom pool |
| --- | --- |
| Shared pool | Independently created pool |
| Managed by JVM | Managed by application |
| Shared parallel workload | Separate workload |
| No need to create manually | Configure parallelism |

Example:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);

try {
    int result = pool.submit(() ->
        IntStream.rangeClosed(1, 100)
                 .parallel()
                 .sum()
    ).get();

    System.out.println(result);

} catch (Exception e) {
    e.printStackTrace();
} finally {
    pool.shutdown();
}
```

# 11. Important ForkJoinPool methods

| Method | Description |
| --- | --- |
| `submit()` | Submits a task asynchronously |
| `execute()` | Executes a task without returning a result |
| `invoke()` | Executes a task and waits for completion |
| `shutdown()` | Stops accepting new tasks |
| `shutdownNow()` | Attempts to stop active tasks |
| `awaitTermination()` | Waits for pool termination |
| `getParallelism()` | Returns target parallelism |
| `getPoolSize()` | Returns current worker count |
| `getActiveThreadCount()` | Estimates active workers |
| `getQueuedTaskCount()` | Estimates queued tasks |
| `commonPool()` | Returns common pool |

# 12. Advanced example – Find maximum number using ForkJoinPool

Let's create one more complete practical example.

Requirement: Find the maximum element in a large array using parallel processing.

java

```java

import java.util.concurrent.*;
import java.util.Random;

class MaxTask extends RecursiveTask<Integer> {

    private int[] arr;
    private int start;
    private int end;

    private static final int THRESHOLD = 1000;

    public MaxTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        if (end - start <= THRESHOLD) {

            int max = Integer.MIN_VALUE;

            for (int i = start; i < end; i++) {
                max = Math.max(max, arr[i]);
            }

            return max;
        }

        int mid = (start + end) / 2;

        MaxTask left =
            new MaxTask(arr, start, mid);

        MaxTask right =
            new MaxTask(arr, mid, end);

        left.fork();

        int rightMax = right.compute();

        int leftMax = left.join();

        return Math.max(leftMax, rightMax);
    }
}

public class ForkJoinMaxDemo {

    public static void main(String[] args) {

        int[] arr = new int[100000];

        Random random = new Random();

        for (int i = 0; i < arr.length; i++) {
            arr[i] = random.nextInt(1000000);
        }

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            MaxTask task =
                new MaxTask(arr, 0, arr.length);

            int maximum = pool.invoke(task);

            System.out.println("Maximum: " + maximum);

        } finally {
            pool.shutdown();
        }
    }
}
```

Here:

- Array size is 100,000.
- Threshold is 1,000.
- The task divides the array recursively.
- Each small task finds its local maximum.
- Parent tasks combine results using `Math.max()`.

# 13. Important interview questions

Q1. What is ForkJoinPool?

A specialized thread pool that supports divide-and-conquer parallel execution using work stealing.

Q2. What is the difference between fork() and join()?

- `fork()` schedules a task asynchronously.
- `join()` waits for completion and obtains the result.

Q3. What is the difference between RecursiveTask and RecursiveAction?

- RecursiveTask returns a result.
- RecursiveAction does not return a result.

Q4. What is work stealing?

When an idle worker takes tasks from another worker's queue to improve CPU utilization.

Q5. Is ForkJoinPool thread-safe?

Yes. Its scheduling infrastructure is designed for concurrent use. However, shared mutable data accessed by your tasks still needs proper synchronization or safe partitioning.

Q6. Can we create multiple ForkJoinPools?

Yes. You can create multiple custom pools, each with its own parallelism configuration.

Q7. What happens if we don't call shutdown()?

A custom pool may continue keeping worker threads alive. It is good practice to manage its lifecycle.

Q8. Can ForkJoinPool execute blocking tasks?

Yes, but extensive blocking can reduce parallelism. For managed blocking, Java provides `ForkJoinPool.ManagedBlocker`.

Q9. Does fork() always create a new thread?

No. It schedules work in the pool. Existing worker threads are reused.

Q10. Is ForkJoinPool always faster than normal loops?

No. It has scheduling and task-management overhead. It is generally useful when tasks are sufficiently large, CPU-intensive, and can be divided efficiently.

# 14. Practice roadmap – Master ForkJoinPool

Try these exercises in order.

Your practice tracker

0/8 completed

[ ]

1. Calculate sum of 1 to 100

Beginner · Use RecursiveTask\<Integer\>.

[ ]

2. Find maximum and minimum in an array

Beginner · Return local maximum and minimum.

[ ]

3. Multiply array elements by 2

Beginner · Use RecursiveAction.

[ ]

4. Count even numbers in a large array

Intermediate · Divide array ranges and combine counts.

[ ]

5. Find a particular element in an array

Intermediate · Return a matching index or -1.

[ ]

6. Parallel merge sort

Advanced · Divide, sort and merge.

[ ]

7. Parallel matrix addition

Advanced · Divide rows into independent tasks.

[ ]

8. Compare sequential and parallel execution

Advanced · Use System.nanoTime() and large datasets.

## 15. Final mental model

Remember this complete flow:

## ForkJoinPool

Manages worker threads

RecursiveTask / RecursiveAction

Defines the work

fork()

Schedule subtasks

compute()

Perform computation

join()

Collect results

Final Result

Combine all subtasks

My recommendation: Don't just memorize `fork()`, `join()`, and `compute()`. First run the sum-of-array program, debug it, and observe which worker executes each task. Then implement the maximum-number program yourself.

Once you understand those two programs, you will have a strong foundation in ForkJoinPool, recursive parallelism, and work stealing.


---

# ForkJoinPool – Real-Time Coding Scenarios in Java

Let's learn ForkJoinPool through practical, real-world coding scenarios rather than only theoretical examples.

We'll use Java 8-compatible code and gradually move from beginner to advanced interview-level problems.

## 1. Scenario: E-commerce – Calculate total order amount

Requirement: An e-commerce application has 1 million orders. Calculate the total revenue by processing orders in parallel.

Example:

text

```text
Orders:
100, 200, 300, 400, 500, 600, 700, 800

Expected total = 3600
```

### Complete program

java

```java

import java.util.concurrent.*;

class OrderSumTask extends RecursiveTask<Double> {

    private double[] orders;
    private int start;
    private int end;

    private static final int THRESHOLD = 2;

    public OrderSumTask(double[] orders, int start, int end) {
        this.orders = orders;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Double compute() {

        if (end - start <= THRESHOLD) {

            double sum = 0;

            for (int i = start; i < end; i++) {
                sum += orders[i];
            }

            return sum;
        }

        int mid = (start + end) / 2;

        OrderSumTask left =
            new OrderSumTask(orders, start, mid);

        OrderSumTask right =
            new OrderSumTask(orders, mid, end);

        left.fork();

        double rightResult = right.compute();

        double leftResult = left.join();

        return leftResult + rightResult;
    }
}

public class ECommerceDemo {

    public static void main(String[] args) {

        double[] orders = {
            100, 200, 300, 400,
            500, 600, 700, 800
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            OrderSumTask task =
                new OrderSumTask(orders, 0, orders.length);

            double revenue = pool.invoke(task);

            System.out.println("Total Revenue: " + revenue);

        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```text
Total Revenue: 3600.0
```

What you learned:

- RecursiveTask.
- Divide-and-conquer.
- fork(), join(), compute().
- Combining partial results.

## 2. Scenario: Banking – Calculate total balance of customers

Requirement: A bank has thousands of customer accounts. Calculate the total balance across all accounts.

Suppose:

text

```text
Customer 1 = 1000
Customer 2 = 2000
Customer 3 = 3000
Customer 4 = 4000

Total Balance = 10000
```

### Complete program

java

```java

import java.util.concurrent.*;

class BalanceTask extends RecursiveTask<Long> {

    private long[] balances;
    private int start;
    private int end;

    private static final int THRESHOLD = 2;

    BalanceTask(long[] balances, int start, int end) {
        this.balances = balances;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Long compute() {

        if (end - start <= THRESHOLD) {

            long total = 0;

            for (int i = start; i < end; i++) {
                total += balances[i];
            }

            return total;
        }

        int mid = (start + end) / 2;

        BalanceTask left =
            new BalanceTask(balances, start, mid);

        BalanceTask right =
            new BalanceTask(balances, mid, end);

        invokeAll(left, right);

        return left.join() + right.join();
    }
}

public class BankingDemo {

    public static void main(String[] args) {

        long[] balances = {
            1000, 2000, 3000, 4000
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            long total = pool.invoke(
                new BalanceTask(balances, 0, balances.length)
            );

            System.out.println("Total Bank Balance: " + total);

        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```text
Total Bank Balance: 10000
```

Interview concept: Why is `RecursiveTask<Long>` used instead of `RecursiveAction`?

Because we need to return the total balance.

In a real banking application, financial amounts should generally use `BigDecimal`, not floating-point types. This example uses `long` for simplicity.

## 3. Scenario: Employee Management – Increase salaries

Requirement: HR wants to increase every employee's salary by 10%.

We need to update the existing employee data.

This is a perfect example of `RecursiveAction`.

### Complete program

java

```java

import java.util.concurrent.*;

class Employee {

    String name;
    double salary;

    Employee(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
}

class SalaryUpdateTask extends RecursiveAction {

    private Employee[] employees;
    private int start;
    private int end;

    private static final int THRESHOLD = 2;

    SalaryUpdateTask(Employee[] employees, int start, int end) {
        this.employees = employees;
        this.start = start;
        this.end = end;
    }

    @Override
    protected void compute() {

        if (end - start <= THRESHOLD) {

            for (int i = start; i < end; i++) {
                employees[i].salary *= 1.10;
            }

            return;
        }

        int mid = (start + end) / 2;

        SalaryUpdateTask left =
            new SalaryUpdateTask(employees, start, mid);

        SalaryUpdateTask right =
            new SalaryUpdateTask(employees, mid, end);

        invokeAll(left, right);
    }
}

public class EmployeeDemo {

    public static void main(String[] args) {

        Employee[] employees = {
            new Employee("Amit", 30000),
            new Employee("Rahul", 40000),
            new Employee("Priya", 50000),
            new Employee("Neha", 60000)
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            pool.invoke(
                new SalaryUpdateTask(employees, 0, employees.length)
            );

            for (Employee e : employees) {
                System.out.println(
                    e.name + " : " + e.salary
                );
            }

        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```text
Amit : 33000.0
Rahul : 44000.0
Priya : 55000.0
Neha : 66000.0
```

What you learned: `RecursiveAction` modifies shared array elements without returning a result. Each task processes a separate range, so these updates do not conflict.

## 4. Scenario: Product Search – Find a product in a large catalog

Requirement: An application has 1 million products. Search for a particular product ID.

We want to divide the search into smaller tasks.

### Complete program

java

```java

import java.util.concurrent.*;

class ProductSearchTask extends RecursiveTask<Integer> {

    private int[] products;
    private int start;
    private int end;
    private int target;

    private static final int THRESHOLD = 1000;

    ProductSearchTask(
        int[] products, int start, int end, int target
    ) {
        this.products = products;
        this.start = start;
        this.end = end;
        this.target = target;
    }

    @Override
    protected Integer compute() {

        if (end - start <= THRESHOLD) {

            for (int i = start; i < end; i++) {

                if (products[i] == target) {
                    return i;
                }
            }

            return -1;
        }

        int mid = (start + end) / 2;

        ProductSearchTask left =
            new ProductSearchTask(products, start, mid, target);

        ProductSearchTask right =
            new ProductSearchTask(products, mid, end, target);

        left.fork();

        int rightResult = right.compute();

        int leftResult = left.join();

        if (leftResult != -1) {
            return leftResult;
        }

        return rightResult;
    }
}

public class ProductSearchDemo {

    public static void main(String[] args) {

        int[] products = new int[10000];

        for (int i = 0; i < products.length; i++) {
            products[i] = i + 1;
        }

        int target = 7500;

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            int index = pool.invoke(
                new ProductSearchTask(
                    products, 0, products.length, target
                )
            );

            if (index != -1) {
                System.out.println("Product Found at: " + index);
            } else {
                System.out.println("Product Not Found");
            }

        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```text
Product Found at: 7499
```

Note: This example searches an unsorted array. For a sorted array, binary search is generally more efficient. Also, this implementation checks both branches rather than cancelling unnecessary work when a match is found.

## 5. Scenario: Data Analytics – Count transactions above ₹10,000

Requirement: A company has millions of transactions. Count how many transactions exceed ₹10,000.

### Complete program

java

```java

import java.util.concurrent.*;

class TransactionTask extends RecursiveTask<Integer> {

    private int[] transactions;
    private int start;
    private int end;

    private static final int THRESHOLD = 2;

    TransactionTask(int[] transactions, int start, int end) {
        this.transactions = transactions;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        if (end - start <= THRESHOLD) {

            int count = 0;

            for (int i = start; i < end; i++) {

                if (transactions[i] > 10000) {
                    count++;
                }
            }

            return count;
        }

        int mid = (start + end) / 2;

        TransactionTask left =
            new TransactionTask(transactions, start, mid);

        TransactionTask right =
            new TransactionTask(transactions, mid, end);

        invokeAll(left, right);

        return left.join() + right.join();
    }
}

public class TransactionDemo {

    public static void main(String[] args) {

        int[] transactions = {
            5000, 12000, 15000, 3000,
            20000, 8000, 25000, 4000
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            int count = pool.invoke(
                new TransactionTask(
                    transactions, 0, transactions.length
                )
            );

            System.out.println(
                "Transactions above 10000: " + count
            );

        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```text
Transactions above 10000: 4
```

# 6. Scenario: Image Processing – Apply grayscale to an image

Requirement: An application needs to process a large image. Each pixel must be converted into grayscale.

This is a good example of parallel processing without returning a result.

Conceptually:

text

```text
             Large Image
                  |
          -----------------
          |               |
       Left Half       Right Half
          |               |
       Process         Process
          |               |
          -------+-------
                 |
           Updated Image
```

A simplified Java implementation:

java

```java

import java.util.concurrent.*;

class GrayscaleTask extends RecursiveAction {

    private int[][] image;
    private int startRow;
    private int endRow;

    private static final int THRESHOLD = 2;

    GrayscaleTask(int[][] image, int startRow, int endRow) {
        this.image = image;
        this.startRow = startRow;
        this.endRow = endRow;
    }

    @Override
    protected void compute() {

        if (endRow - startRow <= THRESHOLD) {

            for (int i = startRow; i < endRow; i++) {

                for (int j = 0; j < image[i].length; j++) {

                    int pixel = image[i][j];

                    // Simplified grayscale calculation
                    image[i][j] = pixel;
                }
            }

            return;
        }

        int mid = (startRow + endRow) / 2;

        GrayscaleTask left =
            new GrayscaleTask(image, startRow, mid);

        GrayscaleTask right =
            new GrayscaleTask(image, mid, endRow);

        invokeAll(left, right);
    }
}

public class ImageProcessingDemo {

    public static void main(String[] args) {

        int[][] image = {
            {100, 150, 200, 250},
            {120, 160, 210, 240},
            {110, 170, 220, 230},
            {130, 180, 190, 200}
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            pool.invoke(
                new GrayscaleTask(image, 0, image.length)
            );

            System.out.println("Image processing completed");

        } finally {
            pool.shutdown();
        }
    }
}
```

This example demonstrates parallel row processing, but the grayscale calculation is intentionally a placeholder because each integer represents an unspecified pixel encoding. A real RGB implementation would extract the red, green and blue channels and calculate their grayscale intensity.

# 7. Advanced scenario: Parallel Merge Sort

Requirement: Sort 1 million records using ForkJoinPool.

This is a classic divide-and-conquer problem.

DSA Part 11: Heaps, Sorting & Hashing | Wasil Zafar

[wasilzafar.com](<https://www.wasilzafar.com/pages/series/data-structures/dsa-heaps-sorting-hashing.html?utm_source=chatgpt.com>)

### Complete program

java

```java

import java.util.Arrays;
import java.util.concurrent.*;

class MergeSortTask extends RecursiveAction {

    private int[] arr;
    private int start;
    private int end;

    private static final int THRESHOLD = 4;

    MergeSortTask(int[] arr, int start, int end) {
        this.arr = arr;
        this.start = start;
        this.end = end;
    }

    @Override
    protected void compute() {

        if (end - start <= THRESHOLD) {
            Arrays.sort(arr, start, end);
            return;
        }

        int mid = (start + end) / 2;

        MergeSortTask left =
            new MergeSortTask(arr, start, mid);

        MergeSortTask right =
            new MergeSortTask(arr, mid, end);

        invokeAll(left, right);

        merge(mid);
    }

    private void merge(int mid) {

        int[] temp = new int[end - start];

        int i = start;
        int j = mid;
        int k = 0;

        while (i < mid && j < end) {

            if (arr[i] <= arr[j]) {
                temp[k++] = arr[i++];
            } else {
                temp[k++] = arr[j++];
            }
        }

        while (i < mid) {
            temp[k++] = arr[i++];
        }

        while (j < end) {
            temp[k++] = arr[j++];
        }

        System.arraycopy(
            temp, 0, arr, start, temp.length
        );
    }
}

public class ParallelMergeSortDemo {

    public static void main(String[] args) {

        int[] arr = {
            50, 20, 80, 10,
            40, 90, 30, 60
        };

        ForkJoinPool pool = new ForkJoinPool(4);

        try {

            pool.invoke(
                new MergeSortTask(arr, 0, arr.length)
            );

            System.out.println(
                Arrays.toString(arr)
            );

        } finally {
            pool.shutdown();
        }
    }
}
```

Output:

text

```text
[10, 20, 30, 40, 50, 60, 80, 90]
```

This is a genuine divide-and-conquer algorithm: both halves are sorted independently, then merged.

# 8. Important real-world interview questions

| Scenario | Which class? | Why? |
| --- | --- | --- |
| Calculate order revenue | RecursiveTask | Returns sum |
| Update employee salary | RecursiveAction | Modifies data |
| Find maximum transaction | RecursiveTask | Returns maximum |
| Process image pixels | RecursiveAction | Modifies pixels |
| Search product catalog | RecursiveTask | Returns index |
| Count transactions | RecursiveTask | Returns count |
| Parallel merge sort | RecursiveAction | Sorts data |

## 9. Test your understanding

ForkJoinPool coding quiz

0/5 answered

1. You need to calculate the total salary of 1 million employees. Which class should you use?

RecursiveAction

RecursiveTask\<Long\>

Thread

2. You need to update 1 million employee records without returning anything. Which class?

RecursiveTask

RecursiveAction

Callable

3. What happens when you call fork()?

Always creates a new thread

Schedules a task asynchronously

Waits for the result

4. What is the purpose of join()?

Divide a task

Create a pool

Wait for completion and retrieve the result

5. An idle ForkJoinPool worker takes work from another worker. What is this called?

Thread synchronization

Work stealing

Thread sleeping

 Check my answers

## 10. What I recommend learning next

For strong Java developer and backend interviews, learn these topics in this order:

1. ForkJoinPool with RecursiveTask and RecursiveAction.
2. Work stealing and worker thread queues.
3. ForkJoinPool vs ExecutorService.
4. CompletableFuture with custom Executor.
5. Parallel Streams and common ForkJoinPool.
6. Thread starvation and blocking operations.
7. Performance comparison: sequential vs parallel execution.
8. ForkJoinPool in Spring Boot applications.

Next step: I can take you through a complete Spring Boot real-time project where an e-commerce order service uses ForkJoinPool to process thousands of orders concurrently, including controller, service, task classes, configuration, exception handling, and JUnit tests.

---

# ForkJoinPool in Java – Explained with a Real-Time Scenario

ForkJoinPool is a special thread pool in Java designed to execute large tasks by breaking them into smaller tasks and processing them in parallel.

It follows the Divide and Conquer approach.

In simple words:

- Fork: Divide a big task into smaller tasks.
- Join: Combine the results of smaller tasks to get the final result.

Java introduced ForkJoinPool in Java 7.

## 1. Real-time scenario: E-commerce application

Imagine you are working on an Amazon-like e-commerce application.

You need to calculate the total sales of 1 million products.

For example:

Main task: Calculate total sales of 1 million products

1 Million Products

Main task

Subtask 1

Products 1–2,50,000

Subtask 2

Products 2,50,001–5,00,000

Subtask 3

Products 5,00,001–7,50,000

Subtask 4

Products 7,50,001–10,00,000

Combine all results

Join operation

Final Total Sales

Instead of one thread processing all 1 million products, ForkJoinPool divides the work among multiple worker threads.

This can improve performance for CPU-intensive tasks.

## 2. How ForkJoinPool works internally

ForkJoinPool uses a technique called Work Stealing.

Suppose there are 4 worker threads:

- Thread 1 has 3 tasks.
- Thread 2 has 2 tasks.
- Thread 3 has 1 task.
- Thread 4 has no tasks.

Thread 4 does not sit idle. It can steal an available task from another thread's queue.

Demystifying ForkJoinPool: From Submission Queues to Work Stealing | by Sandeep | Jan, 2026 | Medium

[medium.com](<https://medium.com/%40javalearners/demystifying-forkjoinpool-from-submission-queues-to-work-stealing-2159e6c03250?utm_source=chatgpt.com>)

This is called Work Stealing.

Important: Each worker thread generally maintains its own deque (double-ended queue). Idle workers can steal tasks from other workers.

## 3. Java code example

Let's calculate the sum of numbers from 1 to 10 using ForkJoinPool.

java

```java

import java.util.concurrent.*;

class SumTask extends RecursiveTask<Integer> {

    private int start;
    private int end;

    SumTask(int start, int end) {
        this.start = start;
        this.end = end;
    }

    @Override
    protected Integer compute() {

        // Base condition
        if (end - start <= 2) {
            int sum = 0;

            for (int i = start; i <= end; i++) {
                sum += i;
            }

            return sum;
        }

        // Divide task
        int mid = (start + end) / 2;

        SumTask leftTask =
            new SumTask(start, mid);

        SumTask rightTask =
            new SumTask(mid + 1, end);

        // Fork left task asynchronously
        leftTask.fork();

        // Execute right task
        int rightResult = rightTask.compute();

        // Join left task result
        int leftResult = leftTask.join();

        return leftResult + rightResult;
    }
}

public class Main {

    public static void main(String[] args) {

        ForkJoinPool pool = new ForkJoinPool();

        SumTask task = new SumTask(1, 10);

        int result = pool.invoke(task);

        System.out.println("Total Sum: " + result);

        pool.shutdown();
    }
}
```

Output:

text

```text
Total Sum: 55
```

## 4. Understand the important methods

| Method | Purpose |
| --- | --- |
| `fork()` | Schedules a task for asynchronous execution |
| `join()` | Waits for a task and gets its result |
| `compute()` | Contains the actual task logic |
| `invoke()` | Executes a task and waits for its result |
| `shutdown()` | Initiates pool shutdown |

There are two important classes:

- `RecursiveTask<V>` – Used when your task returns a result.
- `RecursiveAction` – Used when your task does not return a result.

## 5. ForkJoinPool vs ExecutorService

| Feature | ExecutorService | ForkJoinPool |
| --- | --- | --- |
| Main purpose | Execute submitted tasks | Execute divided tasks |
| Task splitting | Usually manual | Supports recursive splitting |
| Work stealing | Not its standard model | Yes |
| Best suited for | Independent tasks | Divide-and-conquer tasks |
| Result handling | Future | RecursiveTask |

## 6. Where is ForkJoinPool used in real projects?

Some practical examples:

1. E-commerce: Calculate total sales across millions of products.
2. Banking: Process large datasets for analytics.
3. Big data processing: Perform parallel calculations on large collections.
4. Image processing: Apply transformations to different image regions.
5. Java Streams: Parallel streams use the common ForkJoinPool by default in typical cases.

Example:

java

```java
List<Integer> numbers = Arrays.asList(
    1, 2, 3, 4, 5, 6, 7, 8, 9, 10
);

int sum = numbers.parallelStream()
                 .mapToInt(Integer::intValue)
                 .sum();

System.out.println(sum);
```

This is one way Java uses ForkJoinPool internally.

## 7. Interview questions

Q1. What is ForkJoinPool?

A: A specialized thread pool that divides large tasks into smaller subtasks and executes them in parallel using work stealing.

Q2. What is Work Stealing?

A: When one worker thread becomes idle, it steals tasks from another worker thread's queue to improve CPU utilization.

Q3. Difference between RecursiveTask and RecursiveAction?

A:

- RecursiveTask returns a result.
- RecursiveAction does not return a result.

Q4. What is the common ForkJoinPool?

A: Java provides a shared common ForkJoinPool, accessible using:

java

```java
ForkJoinPool.commonPool();
```

Parallel streams commonly use this pool.

Q5. Should we use ForkJoinPool for database calls or API calls?

A: Generally, no. ForkJoinPool is primarily designed for CPU-intensive divide-and-conquer workloads. Blocking database or network calls can occupy worker threads and reduce parallelism. A suitable executor designed for blocking I/O is often better.

## 8. Remember this simple concept

# ForkJoinPool = Divide + Execute + Combine

- Fork → Break big task into small tasks.
- Execute → Multiple worker threads process tasks.
- Work Stealing → Idle threads take available work.
- Join → Combine results.

My suggestion: For Java interviews, understand these three concepts deeply:

1. ForkJoinPool architecture.
2. Work Stealing algorithm.
3. Difference between ForkJoinPool and CompletableFuture.

These are commonly connected when interviewers ask about Java multithreading and concurrency.


----
Let's understand all 3 concepts from a Java backend developer and real-time project perspective, followed by scenario-based interview questions and answers.

# 1. ForkJoinPool Architecture

ForkJoinPool is a thread pool that internally manages worker threads and task queues to execute smaller tasks in parallel.

### Real-time scenario: E-commerce order analytics

Suppose your e-commerce application needs to calculate revenue from 10 lakh orders.

Instead of processing all orders using one thread, ForkJoinPool divides the work into smaller tasks.

Java Multithreading, Concurrency, and Parallelism — Part 22.3 | by KRISHNA KISHORE V | Medium

[krishnakishorev.medium.com](<https://krishnakishorev.medium.com/java-multithreading-concurrency-and-parallelism-part-22-3-9bc0429adc2b?utm_source=chatgpt.com>)

### How architecture works

1. ForkJoinPool: Manages worker threads.
2. Worker threads: Execute tasks.
3. Task queue: Stores pending tasks.
4. Fork: Divides a big task into smaller tasks.
5. Join: Collects the results of subtasks.

For example:

| Thread | Assigned work |
| --- | --- |
| Worker-1 | Orders 1–250000 |
| Worker-2 | Orders 250001–500000 |
| Worker-3 | Orders 500001–750000 |
| Worker-4 | Orders 750001–1000000 |

Each worker processes its assigned work, and the results are combined.

Important interview point:

ForkJoinPool creates approximately one worker per available processor by default, although the actual parallelism and execution behavior can vary.

You can check the number of available processors:

java

```java
System.out.println(
    Runtime.getRuntime().availableProcessors()
);
```

Create your own pool:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);
```

Here, the target parallelism is 4.

# 2. Work Stealing Algorithm

This is one of the most important ForkJoinPool interview topics.

### Real-time scenario

Suppose your application has 4 worker threads processing customer reports.

Initially:

| Worker | Tasks |
| --- | --- |
| Worker-1 | 5 tasks |
| Worker-2 | 4 tasks |
| Worker-3 | 2 tasks |
| Worker-4 | 0 tasks |

Worker-4 finishes its tasks and becomes idle.

What happens now?

Instead of sitting idle, Worker-4 can steal a task from another worker's queue.

Discover how ForkJoinPool powers Java's high-performance parallel processing - DEV Community

[dev.to](<https://dev.to/headf1rst/discover-how-forkjoinpool-powers-javas-high-performance-parallel-processing-3pn7?utm_source=chatgpt.com>)

### How work stealing happens

- Each worker generally has its own deque (double-ended queue).
- A worker executes its own tasks, typically from one end.
- An idle worker tries to steal a task from another worker's deque, generally from the opposite end.
- This helps balance the workload.

### Why is work stealing useful?

Imagine:

- Worker-1 has 10 tasks.
- Worker-2 has 2 tasks.
- Worker-3 has 1 task.
- Worker-4 has 0 tasks.

Without work stealing, Worker-4 would remain idle.

With work stealing, Worker-4 can help Worker-1.

Interview answer:

Work stealing is a load-balancing technique in ForkJoinPool where idle worker threads steal available tasks from busy worker threads to improve CPU utilization and reduce execution time.

# 3. ForkJoinPool vs CompletableFuture

This is a very important topic for Java 8+ interviews.

Both support asynchronous and parallel execution, but their primary purposes are different.

### Real-time scenario: E-commerce checkout

Suppose a customer places an order.

Your application needs to perform three independent operations:

1. Check product inventory.
2. Calculate payment.
3. Calculate delivery charges.

These operations can run asynchronously.

Customer places order

Inventory

Check stock

Payment

Calculate payment

Delivery

Calculate charges

Combine results

Continue checkout

CompletableFuture is very useful for this kind of asynchronous workflow.

### CompletableFuture example

java

```java
import java.util.concurrent.*;

public class OrderService {

    public static void main(String[] args) {

        CompletableFuture<String> inventory =
            CompletableFuture.supplyAsync(() -> {
                return "Inventory checked";
            });

        CompletableFuture<String> payment =
            CompletableFuture.supplyAsync(() -> {
                return "Payment calculated";
            });

        CompletableFuture<String> delivery =
            CompletableFuture.supplyAsync(() -> {
                return "Delivery calculated";
            });

        CompletableFuture<Void> allTasks =
            CompletableFuture.allOf(
                inventory, payment, delivery
            );

        allTasks.thenRun(() -> {
            System.out.println(inventory.join());
            System.out.println(payment.join());
            System.out.println(delivery.join());
            System.out.println("Order processing completed");
        }).join();
    }
}
```

### ForkJoinPool vs CompletableFuture comparison

| Feature | ForkJoinPool | CompletableFuture |
| --- | --- | --- |
| Purpose | Parallel task execution | Asynchronous programming |
| Main concept | Fork and Join | Future and callbacks |
| Work stealing | Yes | Can use ForkJoinPool underneath |
| Task splitting | RecursiveTask/RecursiveAction | Not inherently recursive |
| Chaining | Not its main feature | thenApply, thenCompose |
| Combining results | join() | allOf(), thenCombine() |

Important: CompletableFuture is not a replacement for ForkJoinPool.

CompletableFuture can internally use ForkJoinPool's common pool when you don't specify an executor.

You can also provide your own executor:

java

```java
ExecutorService executor =
    Executors.newFixedThreadPool(5);

CompletableFuture<String> future =
    CompletableFuture.supplyAsync(
        () -> "Order processed",
        executor
    );
```

This is useful when you want to control which threads execute your asynchronous operations.

# 4. Scenario-based interview questions and answers

These are practical questions an interviewer might ask a Java backend developer.

### Scenario 1: One worker thread is idle, but another has many tasks. What happens?

Question: Suppose you have 4 worker threads. Worker-1 has 10 tasks, Worker-2 has 5 tasks, Worker-3 has 2 tasks, and Worker-4 has no tasks. How does ForkJoinPool handle this?

Answer:

ForkJoinPool uses work stealing.

Worker-4 can steal an available task from another worker's deque and execute it.

This improves load balancing and CPU utilization.

### Scenario 2: You have 10 million records. Which approach would you use?

Question: Your application needs to calculate the total amount of 10 million transaction records. Would you use a normal thread pool or ForkJoinPool?

Answer:

If the calculation is CPU-intensive, I would consider ForkJoinPool.

I would divide the records into smaller chunks, process them in parallel, and combine their results.

However, I would benchmark the implementation because parallel processing has overhead.

### Scenario 3: Your application calls 3 external APIs.

Question: You need to call customer, payment, and delivery APIs simultaneously. Which would you choose: ForkJoinPool or CompletableFuture?

Answer:

I would generally choose CompletableFuture because it supports asynchronous execution and combining results.

For example:

java

```java
CompletableFuture<Customer> customer =
    CompletableFuture.supplyAsync(
        () -> customerApi.getCustomer()
    );

CompletableFuture<Payment> payment =
    CompletableFuture.supplyAsync(
        () -> paymentApi.getPayment()
    );

CompletableFuture<Delivery> delivery =
    CompletableFuture.supplyAsync(
        () -> deliveryApi.getDelivery()
    );

CompletableFuture.allOf(
    customer, payment, delivery
).join();
```

For production API calls, I would normally configure a dedicated executor rather than blindly using the common ForkJoinPool.

### Scenario 4: What happens if you use ForkJoinPool for database operations?

Question: Your application needs to execute 100 database queries. Can you use ForkJoinPool?

Answer:

Technically, yes. But it is generally not the best choice.

Reason:

- Database operations are blocking I/O operations.
- Worker threads can remain blocked while waiting for database responses.
- Other CPU-intensive tasks may get delayed.
- Database connection pool limits can become a bottleneck.

I would generally use a dedicated executor or an appropriate asynchronous database client.

### Scenario 5: What is the difference between fork() and join()?

Answer:

- `fork()` schedules a task for asynchronous execution.
- `join()` waits for the task to complete and retrieves its result.

Example:

java

```java
leftTask.fork();

int rightResult = rightTask.compute();

int leftResult = leftTask.join();

return leftResult + rightResult;
```

Here, the left task is scheduled while the current worker computes the right task. Then the left result is retrieved.

### Scenario 6: What happens if you create too many threads?

Answer:

Creating too many threads can cause:

- High memory consumption.
- Excessive context switching.
- CPU overhead.
- Reduced application performance.

For CPU-intensive workloads, a good starting point is to configure parallelism around the available processor count and benchmark.

### Scenario 7: What is the common ForkJoinPool?

Answer:

Java provides a shared ForkJoinPool that can be accessed using:

java

```java
ForkJoinPool pool =
    ForkJoinPool.commonPool();
```

Parallel streams and CompletableFuture asynchronous methods without an explicitly supplied executor commonly use this pool.

One important consideration is that blocking tasks in the common pool can affect unrelated workloads using the same pool.

### Scenario 8: Can ForkJoinPool execute tasks recursively?

Answer:

Yes. This is its main strength.

For example:

- Divide 1 million records into 2 parts.
- Divide each part into 2 more parts.
- Continue until each task contains a small number of records.
- Process smaller tasks.
- Combine results using join().

This is called Divide and Conquer.

# 5. Test your interview knowledge

Try answering these questions. Select your answer to see whether you understand the concept.

Java Concurrency Quiz

0/5 answered

1. What is the primary purpose of Work Stealing?

Create more worker threads

Balance work between worker threads

Stop all worker threads

Execute only one task

2. Which class should you extend when your task returns a result?

RecursiveAction

Thread

RecursiveTask

ExecutorService

3. Which is generally better for coordinating multiple external API calls?

RecursiveAction

CompletableFuture

Thread.sleep()

synchronized

4. What does ForkJoinPool use internally for work stealing?

A deque for worker tasks

A database table

A single global FIFO queue only

A file system

5. Should you blindly use the common ForkJoinPool for blocking database calls?

Yes, always

No, use a suitable dedicated executor or async client

Only with RecursiveTask

It is mandatory

 Submit answers

## 6. Final interview revision

Remember these distinctions:

| Concept | One-line explanation |
| --- | --- |
| ForkJoinPool | Executes divided tasks in parallel |
| Work Stealing | Idle threads steal work from busy threads |
| RecursiveTask | Task that returns a result |
| RecursiveAction | Task that doesn't return a result |
| CompletableFuture | Handles asynchronous computations |
| CommonPool | Shared ForkJoinPool provided by Java |
| fork() | Schedules a task |
| join() | Waits for and retrieves a result |

My recommended next topic: Learn how ForkJoinPool, CompletableFuture, ExecutorService, and parallelStream work together in a real Spring Boot microservice. This is a very useful combination for Java 8+ and senior Java developer interviews.

----

Great\! Let's build a real-time Spring Boot microservice scenario that combines all four concepts:

1. ForkJoinPool
2. CompletableFuture
3. ExecutorService
4. ParallelStream

We'll understand when to use each one, how they work together, and what interviewers expect you to explain.

# 1. Real-time project scenario: E-commerce Order Service

Imagine you are developing an Order Service in a Spring Boot microservices architecture.

When a customer places an order, your application needs to:

- Fetch customer details from Customer Service.
- Check product availability from Inventory Service.
- Calculate payment from Payment Service.
- Calculate delivery charges.
- Calculate total order value for multiple products.

Some operations can happen independently, so we can execute them concurrently.

Order Service (Spring Boot)

Customer places an order

Customer Service

Customer details

Inventory Service

Stock availability

Payment Service

Payment processing

Delivery Service

Delivery charges

Combine results

Complete order processing

# 2. Understand where each concept fits

| Technology | Usage in our project |
| --- | --- |
| ExecutorService | Manage threads for blocking API calls |
| CompletableFuture | Call multiple services asynchronously |
| ForkJoinPool | Parallel CPU-intensive calculations |
| ParallelStream | Process large collections in parallel |

Let's understand them through code.

# 3. ExecutorService – Managing threads

Suppose your application needs to call external services.

You don't want to create a new thread manually for every request.

ExecutorService manages a reusable pool of threads.

java

```java
ExecutorService executor =
    Executors.newFixedThreadPool(10);

Future<String> future = executor.submit(() -> {
    return "Customer details fetched";
});

System.out.println(future.get());

executor.shutdown();
```

Real-time understanding:

- Your Spring Boot application receives a request.
- It submits work to ExecutorService.
- An available worker thread executes it.
- The result is returned through Future.

In production, you can configure this through Spring.

java

```java
@Configuration
public class ExecutorConfig {

    @Bean("apiExecutor")
    public ExecutorService apiExecutor() {
        return Executors.newFixedThreadPool(10);
    }
}
```

For a production application, also consider graceful shutdown and bounded task queues to prevent excessive task accumulation.

# 4. CompletableFuture – Calling multiple APIs asynchronously

Now suppose you need customer, inventory and delivery information.

Instead of calling one API and waiting, then calling the next, you can start all three independently.

java

```java
@Service
public class OrderService {

    @Autowired
    @Qualifier("apiExecutor")
    private ExecutorService executor;

    public void processOrder() {

        CompletableFuture<String> customer =
            CompletableFuture.supplyAsync(
                () -> "Customer details",
                executor
            );

        CompletableFuture<String> inventory =
            CompletableFuture.supplyAsync(
                () -> "Inventory checked",
                executor
            );

        CompletableFuture<String> delivery =
            CompletableFuture.supplyAsync(
                () -> "Delivery calculated",
                executor
            );

        CompletableFuture.allOf(
            customer, inventory, delivery
        ).join();

        System.out.println(customer.join());
        System.out.println(inventory.join());
        System.out.println(delivery.join());
    }
}
```

### What happens?

Three independent operations

1. Customer API
   AsyncFetch customer information.
2. Inventory API
   AsyncCheck product availability.
3. Delivery API
   AsyncCalculate delivery charges.
4. allOf() Wait until all three futures complete.
5. join() Retrieve the results.

Important methods to remember:

| Method | Purpose |
| --- | --- |
| `supplyAsync()` | Executes async work and returns a value |
| `runAsync()` | Executes async work without a result |
| `thenApply()` | Transforms the result |
| `thenCompose()` | Chains another asynchronous operation |
| `thenCombine()` | Combines two independent results |
| `allOf()` | Waits for multiple futures |
| `exceptionally()` | Handles an exception |
| `handle()` | Handles success or failure |

Interview tip: CompletableFuture does not automatically make an operation non-blocking. If you call a blocking HTTP client inside `supplyAsync()`, that worker thread remains occupied while waiting for the response.

# 5. ForkJoinPool – Processing large calculations

Suppose your order contains 1 million product records, and you need to calculate the total order value.

This is a CPU-intensive task.

ForkJoinPool can divide the calculation into smaller tasks.

java

```java
import java.util.concurrent.*;

class TotalTask extends RecursiveTask<Double> {

    private final double[] prices;
    private final int start;
    private final int end;

    TotalTask(double[] prices, int start, int end) {
        this.prices = prices;
        this.start = start;
        this.end = end;
    }

    @Override
    protected Double compute() {

        if (end - start <= 1000) {

            double sum = 0;

            for (int i = start; i < end; i++) {
                sum += prices[i];
            }

            return sum;
        }

        int mid = (start + end) / 2;

        TotalTask left =
            new TotalTask(prices, start, mid);

        TotalTask right =
            new TotalTask(prices, mid, end);

        left.fork();

        double rightResult = right.compute();

        double leftResult = left.join();

        return leftResult + rightResult;
    }
}
```

Execution:

java

```java
ForkJoinPool pool = new ForkJoinPool(4);

double total = pool.invoke(
    new TotalTask(prices, 0, prices.length)
);

System.out.println(total);

pool.shutdown();
```

Here:

- The large array is divided into smaller chunks.
- Worker threads process different chunks.
- Work stealing helps balance the tasks.
- Results are combined.

# 6. ParallelStream – Processing collections

Suppose you have a list of 10 lakh orders and want to calculate the total revenue.

Using a normal stream:

java

```java
double total = orders.stream()
    .mapToDouble(Order::getAmount)
    .sum();
```

Using parallelStream:

java

```java
double total = orders.parallelStream()
    .mapToDouble(Order::getAmount)
    .sum();
```

The parallel stream processes elements in parallel using the common ForkJoinPool by default in typical configurations.

Important difference:

- `stream()` processes elements sequentially.
- `parallelStream()` enables parallel processing.
- Parallel processing is not guaranteed to be faster. It depends on workload, data size, splitting cost and available resources.

Avoid using parallelStream for blocking database or API calls.

# 7. How all four concepts work together

Let's put everything together in an actual backend architecture.

The 8 Essential Ways to Implement Asynchronous Programming in Java | by JIN | CodeToDeploy | Medium

[medium.com](<https://medium.com/codetodeploy/the-8-essential-ways-to-implement-asynchronous-programming-in-java-9d65de699e2a?utm_source=chatgpt.com>)

| Step | Technology | Responsibility |
| --- | --- | --- |
| 1 | Spring Boot | Receives order request |
| 2 | ExecutorService | Manages API-call worker threads |
| 3 | CompletableFuture | Executes independent API calls |
| 4 | ForkJoinPool | Performs CPU-intensive calculations |
| 5 | ParallelStream | Processes large collections |
| 6 | CompletableFuture | Combines asynchronous results |
| 7 | Spring Boot | Returns response |

One important architecture consideration: don't put every operation into every concurrency abstraction just because they are available. Choose the simplest appropriate abstraction for each workload.

# 8. Scenario-based senior Java interview questions

These are especially useful for 4–8 years of Java experience.

Q1. Your application calls 5 microservices. Each API takes 2 seconds. How can you reduce response time?

Answer:

Use CompletableFuture to execute independent API calls concurrently with a dedicated executor.

If they genuinely run in parallel, total waiting time can approach the duration of the slowest call rather than the sum of all five durations. Network, thread and downstream limits still apply.

Q2. Your CompletableFuture API call is taking too long. What will you do?

Answer:

- Configure connection and request timeouts.
- Check downstream API performance.
- Use a dedicated executor.
- Configure appropriate thread-pool sizing.
- Add exception handling and monitoring.
- Avoid blocking the common ForkJoinPool.

Q3. What happens if one CompletableFuture fails inside allOf()?

Answer:

`allOf()` completes exceptionally if one or more futures fail. We can handle the failure using `exceptionally()` or `handle()`.

java

```java
CompletableFuture.allOf(f1, f2, f3)
    .exceptionally(ex -> {
        System.out.println(
            "Error: " + ex.getMessage()
        );
        return null;
    });
```

Q4. Can we use CompletableFuture and ForkJoinPool together?

Answer:

Yes. CompletableFuture can use ForkJoinPool internally.

java

```java
ForkJoinPool pool = new ForkJoinPool(4);

CompletableFuture<Integer> future =
    CompletableFuture.supplyAsync(
        () -> 100 + 200,
        pool
    );

System.out.println(future.join());

pool.shutdown();
```

Q5. Your application has 1000 incoming requests. Should you create 1000 threads?

Answer:

No. Use a controlled thread pool, appropriate request limits, bounded queues and backpressure. Thread pools should be sized according to workload and downstream capacity.

# 9. Test your understanding – Real interview situations

Senior Java interview practice

0/5 completed

1. You need to call Customer, Payment and Inventory services independently. Which is most suitable?

RecursiveTask

CompletableFuture

RecursiveAction

Thread.sleep

2. You have 5 million records and need CPU-intensive calculations. What would you consider?

ForkJoinPool

Synchronized methods only

Database connection pool

Thread.sleep

3. What is the default executor commonly used by supplyAsync() without an executor argument?

New thread every time

Common ForkJoinPool

Tomcat thread pool

Database pool

4. One API call fails in CompletableFuture.allOf(). What happens?

All results automatically become successful

The combined future completes exceptionally

JVM shuts down

All threads are killed

5. Which is generally inappropriate for blocking HTTP calls?

Dedicated bounded executor

Suitable asynchronous HTTP client

Blindly using common ForkJoinPool

Timeout configuration

 Check my answers

## 10. What I recommend learning next

To become confident in Java concurrency interviews, the next important topic is thread pool internals and production troubleshooting.

Focus on:

- Core pool size vs maximum pool size.
- Queue capacity.
- Rejection policies.
- Thread starvation.
- Deadlocks.
- Race conditions.
- How to identify thread-pool issues in a Spring Boot application.

These concepts help you answer not just theoretical questions, but also real production troubleshooting scenarios.
