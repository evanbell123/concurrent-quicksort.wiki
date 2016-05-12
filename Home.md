Multithreaded Hybrid Sorting Technique
Algorithm: Hybrid sorting technique (quicksort partitions and merge them together)
1. Partition list of items
2. Execute quicksort on each partition
3. Merge partitions into a single sorted list
Algorithm Drawback:
Merging each partition back together is expensive.

Prediction: The running time depends on both the number of partitions and the number of threads in the thread pool. The optimal situation is when the number of threads equals the number of CPU cores, and the number of threads equals the number of threads. This way each core is responsible for one partition. 
Method: In order test my prediction, I need to record running times for a varying number of partitions and thread pool sizes. I will record run times for 2, 4, 8, 16, and 32 partitions. For each number of partitions, I will record the running time for thread pool sizes of 2, 4, 8, 16, and 32 threads. I will repeat each scenario 10 times, record the run times, and compute the average for each scenario.
Results:
 
 
From what I have found, altering the number of threads in the thread pool doesn’t have a great effect on the running time. What does have a significant effect is altering the number of partitions that have to be merged backed together after they have been individually sorted. The average running time for two partitions is 5988.9ms. The average running time for four partitions goes down by 2.6% which is 5830.8ms. Splitting the dataset into 8 partitions decreases the average running time by 1.1%, which is 5759.2ms. The average running time then starts increasing as we split the data into more partitions. The average running time increases by 3.9% when splitting the data into 16 partitions, which is 5990.9ms. The average time greatly increases when splitting the data into 32 partitions. The running time increases by 17.3%, which becomes 7027.7ms.
Even though altering the number of threads didn’t have a significant effect on running time, it may have had some effect. The best case scenario for running this algorithm with two partitions is by using a thread pool of 16 threads, and the worst case is a thread pool of 4 threads. The best case scenario for running this algorithm with four partitions is by using a thread pool of 1 thread, and the worst case is a thread pool of 16 threads. The best case scenario for running this algorithm with eight partitions is by using a thread pool of 16 threads, and the worst case is a thread pool of 2 threads. The best case scenario for running this algorithm with sixteen partitions is by using a thread pool of 32 threads, and the worst case is a thread pool of 1 thread. The best case scenario for running this algorithm with thirty-two partitions is by using a thread pool of 8 threads, and the worst case is a thread pool of 1 thread. 
What I plan to do in the future is find a better way to merge each partition back together in a single sorted list. Once I do this, I believe I will find a more accurate representation of the effects of altering the number of threads in the thread pool has on running time.



