Usage:
```
@include grid();
```

## Spaced children

When your columns collapse into a single column, the `$column-margin-top` or $column-margin-bottom` comes into play.
The value is a multiplier that adds a vertical space to any children who are designated with `$column(...)`.
```
@include grid(
	$column-margin-top: 1
)
```