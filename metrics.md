# nominal (factory settings) values


## Web

apiRes: {"min":1,"max":20,"skew":1}

mem: {"min":1048576,"max":4194304,"skew":1,"limit":4718592}

cpu: {"min":0.5,"max":1,"skew":1}


## Quote

apiRes: {"min":1,"max":20,"skew":1}

mem: {"min":1048576,"max":4194304,"skew":1,"limit":4718592}

cpu: {"min":0.1,"max":0.5,"skew":0.25}

## Rating

apiRes: {"min":1,"max":20,"skew":1}

mem: {"min":1048576,"max":4194304,"skew":1,"limit":4718592}

cpu: {"min":0.1,"max":0.5,"skew":0.25}

## Author

apiRes: {"min":1,"max":20,"skew":1}

mem: {"min":1048576,"max":4194304,"skew":1,"limit":4718592}

cpu: {"min":0.1,"max":0.5,"skew":0.25}

## Image

apiRes: {"min":1,"max":20,"skew":1}

mem: {"min":1048576,"max":4194304,"skew":1,"limit":4718592}

cpu: {"min":0.1,"max":0.5,"skew":0.25}

## PDF

apiRes: {"min":1,"max":20,"skew":1}

mem: {"min":1048576,"max":4194304,"skew":1,"limit":4718592}

cpu: {"min":0.1,"max":0.5,"skew":0.25}

---------

## API Response (delay in ms)

|  service   |   min    |   max    |  skew   |
|------------|----------|----------|---------|
|  web       |  500     |  3000    | 1       |
|  quote     |  200     |  2000    | 1       |
|  rating    |  400     |  2500    | 1       |
|  author    |  1000    |  3000    | 1       |
|  image     |  800     |  3200    | 1       |
|  pdf       |  1100    |  4000    | 1       |


## CPU Usage % (simulated)

|  service   |   min    |   max    |  skew   |
|------------|----------|----------|---------|
|  web       |  0.25    |  0.75    | 1       |
|  quote     |  0.4     |  0.65    | 1       |
|  rating    |  0.2     |  0.4     | 1       |
|  author    |  0.5     |  0.7     | 1       |
|  image     |  0.5     |  0.75    | 1       |
|  pdf       |  0.25    |  0.5     | 1       |

## Mem Usage in bytes (simulated)

|  service   |   min    |   max    |  skew   |  limit  |
|------------|----------|----------|---------|---------|
|  web       |  104857  | 4194304  | 0.25    | 4718592 |
|  quote     |  104857  | 4194304  | 0.35    | 4718592 |
|  rating    |  104857  | 4194304  | 0.75    | 4718592 |
|  author    |  104857  | 4194304  | 0.4     | 4718592 |
|  image     |  104857  | 4194304  | 0.8     | 4718592 |
|  pdf       |  104857  | 4194304  | 0.9     | 4718592 |

