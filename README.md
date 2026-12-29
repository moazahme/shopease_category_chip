
# ShopEase Category Chip

A reusable Flutter category chip widget with selected and unselected states.

## Features

- Customizable category label.
- Selected and unselected styles.
- Rounded design.
- Tap callback support.
- Lightweight and easy to reuse.

## Usage

Import the component:

```dart
import 'category_chip.dart';
```

Example:

```dart
CategoryChip(
  label: 'Electronics',
  isSelected: true,
  onTap: () {
    print('Category selected');
  },
)
```

## Parameters

| Parameter | Type | Description |
|---|---|---|
| label | String | Category name |
| isSelected | bool | Controls selected appearance |
| onTap | VoidCallback | Action when tapped |

## Technologies

- Flutter
- Dart

## Author

Moaz Ahmed

