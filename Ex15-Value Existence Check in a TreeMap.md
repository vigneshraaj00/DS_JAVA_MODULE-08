# Ex15 Value Existence Check in a TreeMap
## DATE: 7.11.2026
## AIM:
To write a Java program that checks whether a given value exists in a TreeMap.

## Algorithm
1. Start the program.
2. Create an empty TreeMap<Integer, String> named map.
3. Read an integer.
4. Repeat the following steps for i = 0 to n–1.
5. Read a string.
6. Check whether the value exists in the TreeMap by print.
7. Stop the program.

## Program:
```
/*
Program to checks whether a given value exists in a TreeMap.
Developed by: Vignesh Raaj
RegisterNumber: 212223230239
*/

import java.util.*;

public class TreeMapValueExistenceCheck {

    public static void checkValue(TreeMap<Integer, String> map, String searchValue) {
        if (map.containsValue(searchValue)) {
            System.out.println("Value \"" + searchValue + "\" exists in the TreeMap.");
        } else {
            System.out.println("Value \"" + searchValue + "\" does not exist in the TreeMap.");
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        TreeMap<Integer, String> map = new TreeMap<>();

        int n = sc.nextInt();

        for (int i = 0; i < n; i++) {
            int key = sc.nextInt();
            sc.nextLine();  
            String value = sc.nextLine();
            map.put(key, value);
        }
        String searchValue = sc.nextLine();

        checkValue(map, searchValue);
        sc.close();
    }
}
```

## Output:

<img width="1091" height="793" alt="514963263-f4bd3cf4-c0ae-4991-81d3-2653f1dc3e8e" src="https://github.com/user-attachments/assets/de4d4851-f0c0-4b30-88ac-491e116bb2fd" />


## Result:
Thus, the program successfully checks whether a specified value exists in a TreeMap using the containsValue() method.
