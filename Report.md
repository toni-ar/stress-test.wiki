# Number of functions started: 50
 - Number of functions that finished successfuly: 40
 - Number of functions that stopped without any exceptions: 10

# ExecutionGuid: `144027f8-2c7c-4cac-9176-18977fd7025c`


# Functions that stopped:

- ProcessId = `1812`
- Function number: 22, 23, 25, 27, 29, 31, 33, 35, 38, 42

- Note that number 17 was on the same process id but it didn't stop

Query:
```
traces
| where customDimensions["DataProcessingStressTestExecutionGuid"] == "144027f8-2c7c-4cac-9176-18977fd7025c"
| summarize arg_max(timestamp,customDimensions["ProcessId"]) by tostring(customDimensions["ProcessId"]) , tostring(customDimensions["DataProcessingStressTestId"])
| order by timestamp
```

Result:
```
timestamp [UTC]	customDimensions_ProcessId	customDimensions_DataProcessingStressTestId	customDimensions_ProcessId1
11/24/2020, 9:36:33.838 AM	1812	20	1812	
11/24/2020, 9:36:32.332 AM	1812	24	1812	
11/24/2020, 9:35:57.979 AM	1812	19	1812	
11/24/2020, 9:35:31.677 AM	1812	21	1812	
11/24/2020, 9:35:09.692 AM	4660	50	4660	
11/24/2020, 9:34:58.245 AM	4660	41	4660	
11/24/2020, 9:34:57.886 AM	4660	45	4660	
11/24/2020, 9:34:52.942 AM	8116	7	8116	
11/24/2020, 9:34:48.010 AM	8116	16	8116	
11/24/2020, 9:34:47.790 AM	8116	15	8116	
11/24/2020, 9:34:47.736 AM	8116	4	8116	
11/24/2020, 9:34:47.463 AM	8116	1	8116	
11/24/2020, 9:34:46.462 AM	8116	2	8116	
11/24/2020, 9:34:40.690 AM	4660	37	4660	
11/24/2020, 9:34:40.517 AM	8116	14	8116	
11/24/2020, 9:34:34.686 AM	8116	10	8116	
11/24/2020, 9:34:26.345 AM	4660	32	4660	
11/24/2020, 9:34:21.504 AM	8116	9	8116	
11/24/2020, 9:34:13.971 AM	4660	30	4660	
11/24/2020, 9:33:50.367 AM	8116	6	8116	
11/24/2020, 9:33:45.029 AM	4660	34	4660	
11/24/2020, 9:33:40.753 AM	5332	49	5332	
11/24/2020, 9:33:39.281 AM	8116	11	8116	
11/24/2020, 9:33:39.238 AM	1812	18	1812	
11/24/2020, 9:33:34.666 AM	8116	13	8116	
11/24/2020, 9:33:32.514 AM	4660	28	4660	
11/24/2020, 9:33:30.005 AM	8116	3	8116	
11/24/2020, 9:33:29.413 AM	4460	46	4460	
11/24/2020, 9:33:27.861 AM	8116	8	8116	
11/24/2020, 9:33:23.382 AM	3692	47	3692	
11/24/2020, 9:33:16.750 AM	1232	48	1232	
11/24/2020, 9:33:05.478 AM	3692	43	3692	
11/24/2020, 9:33:04.076 AM	5332	44	5332	
11/24/2020, 9:33:02.174 AM	8116	5	8116	
11/24/2020, 9:32:54.004 AM	8116	12	8116	
11/24/2020, 9:32:28.525 AM	3692	39	3692	
11/24/2020, 9:31:44.659 AM	4660	26	4660	
11/24/2020, 9:31:29.723 AM	5332	40	5332	
11/24/2020, 9:31:20.774 AM	3692	36	3692	
11/24/2020, 9:30:49.574 AM	1812	35	1812	
11/24/2020, 9:30:20.821 AM	1812	42	1812	
11/24/2020, 9:30:10.242 AM	1812	17	1812	
11/24/2020, 9:30:06.556 AM	1812	38	1812	
11/24/2020, 9:29:30.948 AM	1812	33	1812	
11/24/2020, 9:29:22.389 AM	1812	29	1812	
11/24/2020, 9:29:08.558 AM	1812	25	1812	
11/24/2020, 9:29:05.736 AM	1812	31	1812	
11/24/2020, 9:28:11.037 AM	1812	27	1812	
11/24/2020, 9:27:08.627 AM	1812	23	1812	
11/24/2020, 9:25:33.438 AM	1812	22	1812
```

### Sample log of function number 38 that stopped

```
traces
| union exceptions
| where customDimensions["DataProcessingStressTestExecutionGuid"] == "144027f8-2c7c-4cac-9176-18977fd7025c"
| where customDimensions["DataProcessingStressTestId"] == 38
| order by timestamp
```

```
timestamp [UTC]	severityLevel	itemType	message
11/24/2020, 9:30:06.556 AM	1	trace	Data successfully written to the disk.	
11/24/2020, 9:30:06.556 AM	1	trace	Finding 1000000. prime number...	
11/24/2020, 9:30:05.846 AM	1	trace	Writing random 50MB data...	
11/24/2020, 9:29:56.429 AM	1	trace	File deleted: 'C:\local\Temp\ed7c6bd9-2d69-44af-a573-c6eb93102532.tmp'	
11/24/2020, 9:29:56.429 AM	1	trace	Creating temp at C:\local\Temp\0717b8ae-6e91-4f6b-a0de-7200e6a5ac7a.tmp	
11/24/2020, 9:29:56.414 AM	1	trace	1000000. prime number is: 15485863	
11/24/2020, 9:29:56.414 AM	1	trace	Deleting `C:\local\Temp\ed7c6bd9-2d69-44af-a573-c6eb93102532.tmp`	
11/24/2020, 9:17:03.365 AM	1	trace	Data successfully written to the disk.	
11/24/2020, 9:17:03.365 AM	1	trace	Finding 1000000. prime number...	
11/24/2020, 9:17:00.583 AM	1	trace	Writing random 50MB data...	
11/24/2020, 9:16:50.956 AM	1	trace	Creating temp at C:\local\Temp\ed7c6bd9-2d69-44af-a573-c6eb93102532.tmp	
11/24/2020, 9:16:50.955 AM	1	trace	[DataProcessingStressTest] DataProcessingStressTest function starting...	
11/24/2020, 9:16:50.955 AM	1	trace	[DataProcessingStressTest] Started | Id = 38	
11/24/2020, 9:16:50.955 AM	1	trace	Process should end after ~900 seconds	
```

# Functions that finished

Query:
```
traces
| union exceptions
| where customDimensions["DataProcessingStressTestExecutionGuid"] == "144027f8-2c7c-4cac-9176-18977fd7025c"
| search "Finished"
| order by message
```

Result:
```	
timestamp [UTC]	itemType	message
11/24/2020, 9:34:21.504 AM	trace	[DataProcessingStressTest] Finished | Id = 9	
11/24/2020, 9:33:27.861 AM	trace	[DataProcessingStressTest] Finished | Id = 8	
11/24/2020, 9:34:52.942 AM	trace	[DataProcessingStressTest] Finished | Id = 7	
11/24/2020, 9:33:50.367 AM	trace	[DataProcessingStressTest] Finished | Id = 6	
11/24/2020, 9:35:09.692 AM	trace	[DataProcessingStressTest] Finished | Id = 50	
11/24/2020, 9:33:02.174 AM	trace	[DataProcessingStressTest] Finished | Id = 5	
11/24/2020, 9:33:40.752 AM	trace	[DataProcessingStressTest] Finished | Id = 49	
11/24/2020, 9:33:16.750 AM	trace	[DataProcessingStressTest] Finished | Id = 48	
11/24/2020, 9:33:23.381 AM	trace	[DataProcessingStressTest] Finished | Id = 47	
11/24/2020, 9:33:29.412 AM	trace	[DataProcessingStressTest] Finished | Id = 46	
11/24/2020, 9:34:57.886 AM	trace	[DataProcessingStressTest] Finished | Id = 45	
11/24/2020, 9:33:04.076 AM	trace	[DataProcessingStressTest] Finished | Id = 44	
11/24/2020, 9:33:05.478 AM	trace	[DataProcessingStressTest] Finished | Id = 43	
11/24/2020, 9:34:58.245 AM	trace	[DataProcessingStressTest] Finished | Id = 41	
11/24/2020, 9:31:29.723 AM	trace	[DataProcessingStressTest] Finished | Id = 40	
11/24/2020, 9:34:47.735 AM	trace	[DataProcessingStressTest] Finished | Id = 4	
11/24/2020, 9:32:28.525 AM	trace	[DataProcessingStressTest] Finished | Id = 39	
11/24/2020, 9:34:40.689 AM	trace	[DataProcessingStressTest] Finished | Id = 37	
11/24/2020, 9:31:20.774 AM	trace	[DataProcessingStressTest] Finished | Id = 36	
11/24/2020, 9:33:45.029 AM	trace	[DataProcessingStressTest] Finished | Id = 34	
11/24/2020, 9:34:26.345 AM	trace	[DataProcessingStressTest] Finished | Id = 32	
11/24/2020, 9:34:13.970 AM	trace	[DataProcessingStressTest] Finished | Id = 30	
11/24/2020, 9:33:30.005 AM	trace	[DataProcessingStressTest] Finished | Id = 3	
11/24/2020, 9:33:32.514 AM	trace	[DataProcessingStressTest] Finished | Id = 28	
11/24/2020, 9:31:43.427 AM	trace	[DataProcessingStressTest] Finished | Id = 26	
11/24/2020, 9:36:32.332 AM	trace	[DataProcessingStressTest] Finished | Id = 24	
11/24/2020, 9:35:31.677 AM	trace	[DataProcessingStressTest] Finished | Id = 21	
11/24/2020, 9:36:33.838 AM	trace	[DataProcessingStressTest] Finished | Id = 20	
11/24/2020, 9:34:46.462 AM	trace	[DataProcessingStressTest] Finished | Id = 2	
11/24/2020, 9:35:57.979 AM	trace	[DataProcessingStressTest] Finished | Id = 19	
11/24/2020, 9:33:39.238 AM	trace	[DataProcessingStressTest] Finished | Id = 18	
11/24/2020, 9:30:10.242 AM	trace	[DataProcessingStressTest] Finished | Id = 17	
11/24/2020, 9:34:48.010 AM	trace	[DataProcessingStressTest] Finished | Id = 16	
11/24/2020, 9:34:47.790 AM	trace	[DataProcessingStressTest] Finished | Id = 15	
11/24/2020, 9:34:40.516 AM	trace	[DataProcessingStressTest] Finished | Id = 14	
11/24/2020, 9:33:34.666 AM	trace	[DataProcessingStressTest] Finished | Id = 13	
11/24/2020, 9:32:54.003 AM	trace	[DataProcessingStressTest] Finished | Id = 12	
11/24/2020, 9:33:39.281 AM	trace	[DataProcessingStressTest] Finished | Id = 11	
11/24/2020, 9:34:34.686 AM	trace	[DataProcessingStressTest] Finished | Id = 10	
11/24/2020, 9:34:47.213 AM	trace	[DataProcessingStressTest] Finished | Id = 1	
```