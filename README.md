
# Fundamentals_of_Programming - Lab 10: Array Extremes and Counting Values — Build, Test, and Explain with AI

# Course Section
## CIS-165-B030

## Initial Plans for Array Minimum and Maximum and Count Less Programs

### array_min_max.cpp
I plan to create an integer array named `values` with 5 elements. I will use a for loop and `rand()` to populate the array with random integers from 1 through 100. I will then create two integer variables called `smallest` and `largest`, both initialized to the first element of the array. Using another for loop, I will compare each array element to these variables and update them whenever I find a smaller or larger value. Finally, I will display the array, smallest value, and largest value.

### count_less.cpp
I plan to create a named constant called `SIZE` with a value of 10 and an integer array named `values` with 10 elements. I will use a for loop and `rand()` to populate the array with random integers from 1 through 100. I will then ask the user to enter an integer target and create an integer variable called `count`, initialized to 0. Using another for loop, I will check each array element to see if it is strictly less than the target. If it is, I will increase the counter by 1. Finally, I will display the array, target, and count.

## Testing the Programs

| Program and test | Values used | Expected results | Actual results | Match or correction |
|---|---|---|---|---|
| Array Min/Max — positive values | [8, 3, 12, 3, 6] | Smallest = 3; Largest = 12 | Smallest = 3; Largest = 12 | Match |
| Array Min/Max — negative values | [-8, -3, -12, -3, -6] | Smallest = -12; Largest = -3 | Smallest = -12; Largest = -3 | Match |
| Array Min/Max — repeated values | [5, 5, 5, 5, 5] | Smallest = 5; Largest = 5 | Smallest = 5; Largest = 5 | Match |
| Array Min/Max — additional test | [4, 9, -2, 7, 0] | Smallest = -2; Largest = 9 | Smallest = -2; Largest = 9 | Match |
| Count Less — target 10 | [8, 10, 125, 17, 50, 5, 13, 138, 87, 90] | Count = 2 | Count = 2 | Match |
| Count Less — target 0 | Same array, target = 0 | Count = 0 | Count = 0 | Match |
| Count Less — target 200 | Same array, target = 200 | Count = 10 | Count = 10 | Match |
| Count Less — additional test | Same array, target = 50 | Count = 5 | Count = 5 | Match |

### Final Random Runs

**Array Min/Max — Final Random Run**

Values generated: [84, 87, 78, 16, 94]

Expected results: Smallest = 16; Largest = 94

Actual results: Smallest = 16; Largest = 94

Match: Yes

**Count Less — Final Random Run**

Values generated: [84, 87, 78, 16, 94, 36, 87, 93, 50, 22]

Target = 50

Expected result: Count = 3

Actual result: Count = 3

Match: Yes. The values below 50 are 16, 36, and 22. The value 50 itself is not counted.

## Explaining My Code

### Array Min/Max — Why should minimum and maximum start with an actual array element?
The `smallest` and `largest` variables start with `values[0]` because it gives both variables an actual value from the array to compare against. This also allows the program to work correctly when all the values are negative instead of incorrectly assuming that zero is the smallest or largest starting value.

### Array Min/Max — How do your for-loop bounds match the array size?
The array contains 5 elements, so the for loop uses `i < SIZE` with SIZE equal to 5. This allows the loop to visit indexes 0 through 4. The same idea applies to the second program, which has 10 elements and visits indexes 0 through 9.

### Count Less — Why does the count use < rather than <=, and when is the counter initialized?
The program uses `<` instead of `<=` because it only needs to count values strictly less than the target. A value equal to the target should not be included. The counter is initialized to 0 before the for loop because no values have been counted yet.

### Count Less — What do your zero-match, all-match, and repeated-value tests check?
The zero-match test checks that the counter remains at 0 when no array values are below the target. The all-match test checks that all 10 elements are counted when the target is greater than every array value. The repeated-value test checks that the minimum and maximum calculations work correctly when every array element has the same value.

### Count Less — Trace your additional test from the values through the result.
For my additional test, I used the array [8, 10, 125, 17, 50, 5, 13, 138, 87, 90] with a target of 50. The program checks each element using the `<` comparison. The values 8, 10, 17, 5, and 13 are below 50, so the counter increases to 5. Finally, the program displays a count of 5.

## Compiling & Running Both Programs

### array_min_max.cpp

#### To compile
g++ -std=c++17 -Wall -Wextra array_min_max.cpp -o array_min_max

#### To run
./array_min_max

### count_less.cpp

#### To compile
g++ -std=c++17 -Wall -Wextra count_less.cpp -o count_less

#### To run
./count_less

# I restored the random number generation using rand() in both .cpp files after testing with fixed arrays, compiled and ran both programs again, and manually checked the final results.
