# Java Regular Expressions (Regex)

Regular expressions are used for **pattern matching and validation**.

## Common Use Cases

- Email validation
- Phone number validation
- Password validation
- Extracting data from strings

## Example

String email = "test@example.com";

boolean isValid = email.matches("^[A-Za-z0-9+_.-]+@(.+)$");

## Important Classes

- Pattern
- Matcher

## Example

Pattern pattern = Pattern.compile("\\d+");
Matcher matcher = pattern.matcher("abc123");

## Common Problems

1. Validate email address
2. Validate phone number
3. Extract numbers from a string