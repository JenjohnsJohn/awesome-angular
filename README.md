# awesome-angular

Angular resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [angular.dev/tutorials](https://angular.dev/tutorials)
- [angular.dev/guide/signals](https://angular.dev/guide/signals)
- [angular.dev/guide/forms](https://angular.dev/guide/forms)
- [angular/components](https://github.com/angular/components)

## Practical comparison

Build an editable address form. Change the country and check that stale postal-code errors are removed.

Compare computed display state with mutable copies. Count updates after one field changes.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
