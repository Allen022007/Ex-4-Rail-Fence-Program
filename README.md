# Ex-4 Rail-Fence-Program

### IMPLEMENTATION OF RAIL FENCE – ROW & COLUMN TRANSFORMATION TECHNIQUE

# AIM:

### To write a C program to implement the rail fence transposition technique.

# DESCRIPTION:

In the rail fence cipher, the plain text is written downwards and diagonally on successive "rails" of an imaginary fence, then moving up when we reach the bottom rail. When we reach the top rail, the message is written downwards again until the whole plaintext is written out. The message is then read off in rows.

# ALGORITHM:

STEP-1: Read the Plain text.

STEP-2: Arrange the plain text in row columnar matrix format.

STEP-3: Now read the keyword depending on the number of columns of the plain text.

STEP-4: Arrange the characters of the keyword in sorted order and the corresponding columns of the plain text.

STEP-5: Read the characters row wise or column wise in the former order to get the cipher text.
## PROGRAM :
```

#include <stdio.h>
#include <string.h>

int main()
{
    char text[100], cipher[100], decrypted[100];
    char rail[100][100] = {0};
    int key, i, j, row, dir, k = 0, len;

    printf("Enter the Plain Text: ");
    scanf("%99s", text);

    printf("Enter the Key: ");
    scanf("%d", &key);

    len = strlen(text);

    if (key < 2 || key > 100)
    {
        printf("Invalid Key");
        return 0;
    }

    // Encryption
    row = 0;
    dir = 1;

    for (i = 0; i < len; i++)
    {
        rail[row][i] = text[i];

        if (row == 0)
            dir = 1;
        else if (row == key - 1)
            dir = -1;

        row += dir;
    }

    for (i = 0; i < key; i++)
    {
        for (j = 0; j < len; j++)
        {
            if (rail[i][j] != 0)
                cipher[k++] = rail[i][j];
        }
    }

    cipher[k] = '\0';

    printf("Cipher Text: %s\n", cipher);

    // Decryption
    k = 0;

    for (i = 0; i < key; i++)
    {
        for (j = 0; j < len; j++)
        {
            if (rail[i][j] != 0)
                rail[i][j] = cipher[k++];
        }
    }

    row = 0;
    dir = 1;

    for (i = 0; i < len; i++)
    {
        decrypted[i] = rail[row][i];

        if (row == 0)
            dir = 1;
        else if (row == key - 1)
            dir = -1;

        row += dir;
    }

    decrypted[len] = '\0';

    printf("Decrypted Text: %s\n", decrypted);

    return 0;
}

```
## OUTPUT :

<img width="605" height="200" alt="image" src="https://github.com/user-attachments/assets/34dc46a8-16b6-4cc0-98f5-c713f602a31f" />


## RESULT : 
The program is executed successfully




