## Optimalizace

### Redukce volání funkce

```c
void shift_char(char *str) {
    int i;
    for(i=0;i<strlen(str);i++) {
        str[i]++;
    }
}
```

```c
void shift_char(char *str) {
    int i;
    int len=strlen(str);
    for(i=0;i<len;i++) {
        str[i]++;
    }
}
```
### Loop unroling

```c
int i = 0;
while (i < num) {
    a_certain_function(i);
    i++;
}
```

```c
int i = 0;
while (i < num) {
    a_certain_function(i);
    a_certain_function(i+1);
    a_certain_function(i+2);
    a_certain_function(i+3);
    i += 4;
}
```

### Inlining
```c
int get_random_number(void) {
    return 4; 
}

int main(int argc, char **argv) {
    int a = get_random_number();
    printf("%d\n", a);
    return 0;
}
```

```c
int main(int argc, char **argv) {
    int a = 4;
    printf("%d\n", a);
    return 0;
}
```

### Správné využití cache

```c
for (j = 0; j < NUM_COLS; j++) {
    for (i = 0; i < NUM_ROWS; i++) {
        array[i][j] += 1;
    }
}
```

```c
for (i = 0; i < NUM_ROWS; i++) {
    for (j = 0; j < NUM_COLS; j++) {
        array[i][j] += 1;
    }
}
```

### Blokování cache
```c
void matrixproduct(double *a, double *b, double *c, int n) {
    int i,j,k;
    for(i=0; i<n; i++) {
        for(j=0; j<n; j++) {
            for(k=0; k<n; k++) {
               c[i*n+j] += a[i*n+k]*b[k*n+j];
            }
        }
    }
}
```

```c
void matrixproduct(double *a, double *b, double *c, int n) {
    int i,j,k;
    for(i=0; i<n; i+=B) {
        for(j=0; j<n; j+=B) {
            for(k=0; k<n; k+B) {
                // Dealing with the product of the block
                for(i2=i; i2<i+B; i2++) {
                    for(j2=j; j2<j+B; j2++) {
                        for(k2=k; k2<k+B; k2++) {
                            c[i2*n+j2] += a[i2*n+k2]*b[k2*n+j2];
                        }
                    }
                }
            }
        }
    }
}
```