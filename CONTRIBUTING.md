# Contributing to CaloCam

Thank you for your interest in contributing to CaloCam! 🎉

We welcome contributions from everyone. By participating in this project, you agree to follow our guidelines and code of conduct.

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Coding Standards](#coding-standards)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)

---

## 📜 Code of Conduct

### Our Pledge

We are committed to providing a welcoming and inspiring community for all. Please be respectful and constructive in all interactions.

### Unacceptable Behavior

- Harassment, discrimination, or offensive comments
- Trolling or insulting/derogatory comments
- Public or private harassment
- Publishing others' private information

---

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues. When creating a bug report, include:

- **Clear title** and description
- **Steps to reproduce** the problem
- **Expected vs actual behavior**
- **Screenshots** (if applicable)
- **Environment details** (Flutter version, device, OS)

**Bug Report Template:**
```markdown
**Describe the bug**
A clear description of what the bug is.

**To Reproduce**
1. Go to '...'
2. Click on '....'
3. See error

**Expected behavior**
What you expected to happen.

**Screenshots**
If applicable, add screenshots.

**Environment:**
 - Device: [e.g. Pixel 6]
 - OS: [e.g. Android 13]
 - Flutter version: [e.g. 3.9.2]
 - App version: [e.g. 1.0.0]
```

### Suggesting Features

Feature requests are welcome! Please provide:

- **Clear title** and detailed description
- **Use case** - why this feature is needed
- **Proposed solution** - how it might work
- **Alternatives considered**

### Code Contributions

1. **Fork** the repository
2. **Create a branch** for your feature
3. **Make your changes** with clear commits
4. **Add tests** for new functionality
5. **Update documentation** if needed
6. **Submit a pull request**

---

## 🛠️ Development Setup

### Prerequisites

- Flutter SDK 3.9.2 or higher
- Dart SDK 3.0 or higher
- Android Studio or VS Code
- Git

### Setup Steps

1. **Fork and clone**
   ```bash
   git clone https://github.com/YOUR_USERNAME/calocount_app.git
   cd calocount_app
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run tests**
   ```bash
   flutter test
   ```

4. **Run the app**
   ```bash
   flutter run
   ```

### Project Structure

```
lib/
├── core/           # Core functionality
├── data/           # Data layer (models, database)
├── presentation/   # UI layer (screens, widgets)
└── main.dart       # Entry point

test/
├── unit/          # Unit tests
├── widget/        # Widget tests
└── helpers/       # Test utilities
```

---

## 📝 Coding Standards

### Dart Style Guide

Follow [Effective Dart](https://dart.dev/guides/language/effective-dart) guidelines:

#### Naming Conventions

```dart
// Classes: UpperCamelCase
class MealEntryModel { }

// Methods/Variables: lowerCamelCase
void calculateBMI() { }
int totalCalories = 0;

// Constants: lowerCamelCase
const double maxCalories = 3000.0;

// Private members: _lowerCamelCase
String _privateMethod() { }
```

#### Code Organization

```dart
// 1. Imports
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';

// 2. Class documentation
/// Brief description
/// 
/// Detailed explanation
/// Usage example
class MyWidget extends StatelessWidget {
  // 3. Constants
  static const double padding = 16.0;
  
  // 4. Fields
  final String title;
  
  // 5. Constructor
  const MyWidget({super.key, required this.title});
  
  // 6. Overrides
  @override
  Widget build(BuildContext context) {
    return Container();
  }
  
  // 7. Public methods
  void publicMethod() { }
  
  // 8. Private methods
  void _privateMethod() { }
}
```

#### Comments

```dart
// ✅ Good: Explains WHY
// Calculate BMI using Asian standard (BMI >= 23 is overweight)
final bmi = weight / (height * height);

// ❌ Bad: States the obvious
// Divide weight by height squared
final bmi = weight / (height * height);
```

### Widget Best Practices

```dart
// ✅ Use const constructors when possible
const Text('Hello', style: TextStyle(fontSize: 16));

// ✅ Extract reusable widgets
Widget _buildTitle() => Text('Title');

// ✅ Use meaningful names
Widget _buildCalorieProgressRing() { }

// ❌ Avoid deep nesting
// Extract methods instead of nesting 5+ levels
```

### Error Handling

```dart
// ✅ Handle errors gracefully
try {
  await someAsyncOperation();
} catch (e) {
  debugPrint('❌ Error: $e');
  // Show user-friendly message
  if (mounted) {
    ErrorHandler.showErrorSnackBar(context, 'Đã xảy ra lỗi');
  }
}
```

---

## 💬 Commit Messages

### Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks

### Examples

```
feat(camera): add manual focus control

Implement tap-to-focus functionality for better
meal photo quality.

Closes #123
```

```
fix(ai): handle network timeout gracefully

Add retry mechanism with exponential backoff for
API requests. Show user-friendly error message
on timeout.

Fixes #456
```

```
docs(readme): update installation instructions

Add troubleshooting section for common setup issues.
```

---

## 🔄 Pull Request Process

### Before Submitting

- [ ] Code follows style guidelines
- [ ] Self-review of code completed
- [ ] Comments added for complex logic
- [ ] Tests added/updated
- [ ] All tests passing (`flutter test`)
- [ ] No linter errors (`flutter analyze`)
- [ ] Documentation updated (if needed)

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] Widget tests added/updated
- [ ] Manual testing completed

## Screenshots
(if applicable)

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Tests passing
- [ ] Documentation updated
```

### Review Process

1. Submit PR with clear description
2. Wait for automated checks to pass
3. Address reviewer feedback
4. Maintainer approves and merges

---

## 🧪 Testing Guidelines

### Unit Tests

```dart
// Test file: feature_name_test.dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  group('FeatureName Tests', () {
    test('should calculate correctly', () {
      // Arrange
      const input = 10;
      
      // Act
      final result = calculate(input);
      
      // Assert
      expect(result, 20);
    });
  });
}
```

### Widget Tests

```dart
testWidgets('displays meal name', (WidgetTester tester) async {
  // Arrange
  const mealName = 'Phở bò';
  
  // Act
  await tester.pumpWidget(
    MaterialApp(home: MealCard(name: mealName)),
  );
  
  // Assert
  expect(find.text(mealName), findsOneWidget);
});
```

### Test Coverage

- Aim for 70%+ overall coverage
- 100% for critical business logic
- Run: `flutter test --coverage`

---

## 📚 Documentation

### Code Documentation

```dart
/// Calculate Body Mass Index
/// 
/// Formula: BMI = weight(kg) / height(m)²
/// 
/// Example:
/// ```dart
/// final bmi = BMICalculator.calculate(
///   weightKg: 70,
///   heightCm: 170,
/// ); // Returns 24.2
/// ```
/// 
/// Throws [ArgumentError] if weight or height are negative.
static double calculate({
  required double weightKg,
  required double heightCm,
}) {
  // Implementation
}
```

### README Updates

- Keep README.md up to date
- Add examples for new features
- Update screenshots if UI changes

---

## 🎯 Priority Areas

We especially welcome contributions in:

- 🍎 **iOS testing** and optimization
- 🌍 **Internationalization** (multi-language)
- 📊 **New chart types** and visualizations
- 🤖 **AI improvements** (accuracy, speed)
- 📱 **UI/UX enhancements**
- 🧪 **More test coverage**
- 📚 **Documentation** improvements

---

## ❓ Questions?

- **GitHub Discussions:** https://github.com/yourusername/calocount_app/discussions
- **Email:** support@calocam.app

---

## 🙏 Thank You!

Your contributions make CaloCam better for everyone. We appreciate your time and effort!

**Happy Coding!** 🚀

