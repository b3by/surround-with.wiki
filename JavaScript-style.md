## JavaScript

### `if`
Single selection
```
if (/* condition */) {
  $1
}
```

Double selection
```
if ($1) {
  $2
}
```

### `if / else`
Single selection
```
if (/* condition */) {
  $1
} else {
  /* code */
}
```

Double selection
```
if ($1) {
  $2
} else {
  /* code */
}
```

Triple selection
```
if ($1) {
  $2
} else {
  $3
}
```

### `for`
Single selection
```
for (/* loop condition */) {
  $1
}
```

Multiple selection
```
for ($2) {
  $1
}
```

### `while`
Single selection
```
while (/* condition */) {
  $1
}
```

Multiple selection
```
while ($1) {
  $2
}
```

### `do / while`
Single selection
```
do {
  $1
} while (/* condition */)
```

Multiple selection
```
do {
  $1
} while ($2)
```

### `switch / case`
Single selection
```
switch (/* expression */) {
  case /* value */:
    $1
    break;
  default:
    break;
}
```

Multiple selection
```
switch (/* expression */) {
  case /* value */:
    $1
    break;
  case /* value */:
    $2
    break;
  ...
  case /* value */:
    $n
    break;
  default:
    break;
}
```

### `try`
Single selection
```
try {
  $1
}
```

### `try / catch`
Single selection
```
try {
  $1
} catch (error) {
  /* code */
}
```

Multiple selection
```
try {
  $1
} catch (error) {
  $2
}
```

### `try / catch / finally`
Single selection
```
try {
  $1
} catch (error) {
  /* code */
} finally {
  /* code */
}
```

Double selection
```
try {
  $1
} catch (error) {
  $2
} finally {
  /* code */
}
```

Triple selection
```
try {
  $1
} catch (error) {
  $2
} finally {
  $3
}
```