---
title: Working with dependencies
description: How do dependencies work with diplo
---

## Working Working with dependencies

Initilize diplo in your current directory

```php
$ diplo init
```

Then just add a new dependency by typing diplo add <dep\>

```php
$ diplo add natico
```

or add [std](https://deno.land/std) packages

```php
$ diplo add fs --std
```

### Upgrading dependencies

this updates every deno.land/x and deno.land/std package to their latest version and fixes broken packages

```php
$ diplo update
```
