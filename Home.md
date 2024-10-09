Welcome to the django-signals-python-class wiki!

Topic: **Django Signals**

**Question 1: By default are django signals executed synchronously or asynchronously?**

Answer:
* By default, Django signals are executed synchronously. This means that when a signal is sent, the process waits for the signal handler to finish executing before continuing with the next steps.

* To show this in action, imagine you trigger a signal after saving a user, and inside the signal handler, there's a delay of a few seconds. During 
 that delay, the main process waits and does nothing until the signal handler completes.

an example:

![Are Django signals executed synchronously or asynchronously by default](https://github.com/user-attachments/assets/211deb24-3387-4d40-9eec-e26cad0daab7)




**Question 2: Do django signals run in the same thread as the caller?**


Answer:

* Yes, by default, Django signals run in the same thread as the code that sends them. Both the signal and the caller share the same thread, which means they execute in the same flow of execution. You can verify this by checking the thread ID in both the main process and the signal handler.

an example:

![Do Django signals run in the same thread as the caller](https://github.com/user-attachments/assets/ec862ba7-1730-4003-a0c3-0baf6b3b0c05)

If you run this code, you'll notice that the thread IDs are the same, meaning the signal and the main process share the same thread.


**Question 3: By default do django signals run in the same database transaction as the caller?**

Answer:

* Yes, Django signals run within the same database transaction as the code that sends them. This means that if a signal handler throws an exception, the transaction that triggered the signal will roll back, and no changes will be saved to the database.

an example:

![Do Django signals run in the same database transaction as the caller](https://github.com/user-attachments/assets/41db9563-53b3-4f31-828b-b402c3722d5a)

In this case, the exception raised in the signal handler will cause the transaction to roll back, and no new user will be created.


**Topic: Custom Classes in Python**

**Question 4:  You are tasked with creating a Rectangle class with the following requirements:

An instance of the Rectangle class requires length:int and width:int to be initialized.
We can iterate over an instance of the Rectangle class 
When an instance of the Rectangle class is iterated over, we first get its length in the format: {'length': <VALUE_OF_LENGTH>} followed by the width {width: <VALUE_OF_WIDTH>}

Answer: 
an example:
![Custom Classes in Python](https://github.com/user-attachments/assets/8bf223aa-84c1-4cc4-b8e3-57aba8de337b)
