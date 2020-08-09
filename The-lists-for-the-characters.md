Now, since we are making a password generator, we need to give Python a set of characters to use while making the password. This can be done with lists and tuples. Here, we will be using lists since they are easier to understand.

`4. letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o', 'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z']`

This list is for all the letters,both uppercase and lowercase. We will have the numbers and special characters in a different list since the user should be able to choose if numbers and special characters should be included.

`5. more = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '!', '@', '#', '$', '%', '&', '*', '/', '?', '.']`

This list is for all the numbers, from 0 to 9, and a few special characters too. If the user chooses to use numbers and special characters too, this list will be concatenated with the one with letters.

Since we have listed all the necessary characters, you can move over to the next page