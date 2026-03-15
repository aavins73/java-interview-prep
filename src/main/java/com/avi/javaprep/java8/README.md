# Java 8 Streams & Functional Programming

Java 8 introduced several powerful features that simplify data processing.

## Key Features

- Streams API
- Lambda expressions
- Functional interfaces
- Optional class
- Method references

## Common Stream Operations

- filter()
- map()
- reduce()
- collect()
- sorted()
- distinct()

## Example

List<Integer> numbers = List.of(1,2,3,4,5);

numbers.stream()
       .filter(n -> n % 2 == 0)
       .forEach(System.out::println);

Output:
2
4

## Common Problems

1. Remove duplicates from a list
2. Find max/min element
3. Count word frequency
4. Convert list elements to uppercase