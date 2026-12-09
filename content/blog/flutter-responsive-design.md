---
category: General
description: Build a responsive Flutter dashboard with LayoutBuilder,
  MediaQuery, Material 3 navigation, reusable breakpoints and widget tests. No
  extra packages required.
fields:
  related:
    - label: ""
      value: ""
hiddenSections:
  - related
seo_title: "Flutter Responsive Design: Mobile to Desktop Tutorial"
slug: flutter-responsive-design
tags:
  - Flutter
  - Dart
  - Responsive UI
  - LayoutBuilder
  - Material 3
  - Widget Testing
title: "Flutter Responsive Design: Build a Dashboard for Mobile, Tablet and Desktop"
---
A Flutter app can run on Android, iOS, the web and desktop from a single codebase. That does not mean a single fixed layout will work everywhere. A dashboard that fits a 390-pixel-wide phone may waste most of a desktop window, while a desktop-first layout can overflow on a small phone.

The solution is not to multiply every size by the screen width. It is to make layout decisions at the right level: choose navigation based on window size, arrange content based on the space its parent provides, and let text and controls grow naturally.

In this Flutter responsive design tutorial, we will build a Material 3 dashboard with adaptive navigation, responsive metric cards and automated tests. Everything uses Flutter's built-in widgets, with no third-party responsive layout packages.

## What we will build

The sample dashboard has three destinations (Overview, Orders and Settings), four metric cards and a recent activity section. Its structure adapts as follows:

Available window width (logical pixels) Navigation Dashboard content Below 600 Bottom navigation bar Single column on typical phones 600–839 Compact navigation rail Cards wrap according to remaining width 840–1199 Extended navigation rail Multiple card columns when space permits 1200 and above Extended navigation rail Bounded content width; up to four card columns

The exact card count depends on the dashboard's own available width, not the total window width. That distinction matters when sidebars consume space.

## 1. Understand Flutter's layout constraints

Flutter layout follows a simple contract: a parent supplies constraints, the child selects a permitted size, and the parent positions it. A child cannot assume that it owns the entire screen.

Consider a desktop window that is 1000 logical pixels wide. If a navigation rail occupies 240 pixels, the dashboard has only 760 pixels before padding. A card that uses the full window width for its calculations can select a layout that no longer fits.

This is why Flutter provides two complementary tools.

### LayoutBuilder vs MediaQuery

MediaQuery.sizeOf(context) LayoutBuilder Measures Application view size Constraints supplied by the parent Best for Window-level navigation and layout decisions Reusable cards, forms, grids and panels Responds to Changes in view size Changes in local layout constraints

Use `MediaQuery.sizeOf(context)` when deciding whether the application should show bottom navigation or a rail. Use `LayoutBuilder` when a widget needs to fit inside a specific region, such as a dashboard panel or dialog.

Both measurements use logical pixels. A high-density display does not require you to manually multiply widths by device pixel ratio.

For background reading, see Flutter's [adaptive and responsive design documentation](https://docs.flutter.dev/ui/adaptive-responsive) and [LayoutBuilder API](https://api.flutter.dev/flutter/widgets/LayoutBuilder-class.html).

## 2. Create the project

Make sure Flutter is installed, then run:

```
flutter create responsive_dashboard
cd responsive_dashboard
flutter run -d chrome
```

The web target is useful because you can resize the browser window while observing the interface. You can also run the same project on an Android emulator, iOS simulator or supported desktop target.

For a real application, you can separate the implementation into these files:

```
lib/
  main.dart
  layout/
    breakpoints.dart
    adaptive_shell.dart
  features/
    dashboard/
      dashboard_page.dart
      metric_card.dart
```

To keep this tutorial easy to reproduce, the complete sample below can live in `lib/main.dart`.

## 3. Define layout breakpoints

A breakpoint is a width at which an interface changes its structure. It should reflect the minimum space required by the content, not the name of a device.

```
class Breakpoints {
  static const double compact = 600;
  static const double expanded = 840;
  static const double large = 1200;
}
```

The 600 and 840 logical-pixel thresholds are useful starting points for Material-style interfaces. The 1200 threshold is an application-specific choice for additional spacing. Adjust these values when your navigation labels, localization or content require more space.

Avoid device checks such as `Platform.isAndroid` to choose a mobile layout. Android tablets and resizable desktop windows can offer the same width, and both should receive a layout that fits.

## 4. Build an adaptive application shell

Keep the selected destination in one stateful widget. The navigation controls can change without resetting that selection.

On a compact window, use `NavigationBar`. On wider windows, switch to `NavigationRail`. An extended rail makes labels visible when there is enough room.

One additional detail is important: keep the content at a stable position in the widget tree when switching navigation modes. The example uses a consistent `Row` with an optional rail slot and an `IndexedStack` for the destination pages. This preserves page state during navigation and window resizing for this sample.

## 5. Build responsive dashboard cards

A fixed cross-axis count selected from the full screen width is fragile. Instead, calculate the number of cards that can fit within the dashboard itself.

With a preferred minimum card width of 240 and a 16-pixel gap:

```
final columns = ((availableWidth + 16) / (240 + 16))
    .floor()
    .clamp(1, 4)
    .toInt();
final cardWidth = (availableWidth - (columns - 1) * 16) / columns;
```

If there is less than 240 pixels available, the layout falls back to one card that fits the available width. Using a `Wrap` with natural-height cards also avoids the fixed-height assumptions that often cause text overflow when accessibility font sizes increase.

For a large or unbounded collection, use a lazy grid or sliver instead of `Wrap`. Four dashboard metrics do not need lazy construction.

## 6. Complete Flutter responsive dashboard example

Replace `lib/main.dart` with the following code. It includes the shell, adaptive navigation, responsive metric cards and sample activity data. The numbers are illustrative, not real business metrics.

```
import 'package:flutter/material.dart';

void main() => runApp(const DashboardApp());

class Breakpoints {
  static const double compact = 600;
  static const double expanded = 840;
  static const double large = 1200;
}

class DashboardApp extends StatelessWidget {
  const DashboardApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Responsive Dashboard',
      theme: ThemeData(
        useMaterial3: true,
        colorSchemeSeed: Colors.indigo,
      ),
      home: const AdaptiveShell(),
    );
  }
}

class AdaptiveShell extends StatefulWidget {
  const AdaptiveShell({super.key});

  @override
  State<AdaptiveShell> createState() => _AdaptiveShellState();
}

class _AdaptiveShellState extends State<AdaptiveShell> {
  int selectedIndex = 0;

  static const labels = ['Overview', 'Orders', 'Settings'];
  static const icons = [
    Icons.dashboard_outlined,
    Icons.receipt_long_outlined,
    Icons.settings_outlined,
  ];

  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.sizeOf(context).width;
    final compact = width < Breakpoints.compact;
    final extended = width >= Breakpoints.expanded;

    return Scaffold(
      appBar: AppBar(title: Text(labels[selectedIndex])),
      bottomNavigationBar: compact
          ? NavigationBar(
              selectedIndex: selectedIndex,
              onDestinationSelected: (index) {
                setState(() => selectedIndex = index);
              },
              destinations: [
                for (var i = 0; i < labels.length; i++)
                  NavigationDestination(
                    icon: Icon(icons[i]), label: labels[i],
                  ),
              ],
            )
          : null,
      body: SafeArea(
        top: false,
        bottom: !compact,
        child: Row(
          children: [
            // Keep the content in the same slot when navigation changes.
            compact
                ? const SizedBox.shrink()
                : NavigationRail(
                    extended: extended,
                    scrollable: true,
                    selectedIndex: selectedIndex,
                    onDestinationSelected: (index) {
                      setState(() => selectedIndex = index);
                    },
                    destinations: [
                      for (var i = 0; i < labels.length; i++)
                        NavigationRailDestination(
                          icon: Icon(icons[i]),
                          label: Text(labels[i]),
                        ),
                    ],
                  ),
            Expanded(
              child: IndexedStack(
                index: selectedIndex,
                children: const [
                  DashboardPage(),
                  Center(child: Text('Orders page')),
                  Center(child: Text('Settings page')),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

class DashboardPage extends StatelessWidget {
  const DashboardPage({super.key});

  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.sizeOf(context).width;
    final padding = width >= Breakpoints.large ? 32.0 : 16.0;
    final textTheme = Theme.of(context).textTheme;

    return SingleChildScrollView(
      padding: EdgeInsets.all(padding),
      child: Center(
        child: ConstrainedBox(
          constraints: const BoxConstraints(maxWidth: 1280),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              Text('Business overview', style: textTheme.headlineSmall),
              const SizedBox(height: 8),
              Text('Monitor your daily business activity.',
                  style: textTheme.bodyMedium),
              const SizedBox(height: 24),
              LayoutBuilder(
                builder: (context, constraints) {
                  const gap = 16.0;
                  const preferredMinWidth = 240.0;
                  final width = constraints.maxWidth;
                  final columns = ((width + gap) /
                          (preferredMinWidth + gap))
                      .floor()
                      .clamp(1, 4)
                      .toInt();
                  final cardWidth = (width - (columns - 1) * gap) /
                      columns;

                  const metrics = [
                    MetricCard('Revenue', '₹48,500', Icons.payments_outlined),
                    MetricCard('Orders', '128', Icons.shopping_bag_outlined),
                    MetricCard('Customers', '96', Icons.people_outline),
                    MetricCard('Average order', '₹379', Icons.insights_outlined),
                  ];

                  return Wrap(
                    spacing: gap,
                    runSpacing: gap,
                    children: [
                      for (var i = 0; i < metrics.length; i++)
                        SizedBox(
                          key: ValueKey('metric-$i'),
                          width: cardWidth,
                          child: metrics[i],
                        ),
                    ],
                  );
                },
              ),
              const SizedBox(height: 32),
              Text('Recent activity', style: textTheme.titleLarge),
              const SizedBox(height: 12),
              const Card(
                margin: EdgeInsets.zero,
                child: Column(
                  children: [
                    ListTile(
                      leading: Icon(Icons.check_circle_outline),
                      title: Text('Order #1042 completed'),
                      subtitle: Text('Sample activity · Just now'),
                    ),
                    Divider(height: 1),
                    ListTile(
                      leading: Icon(Icons.person_add_outlined),
                      title: Text('New customer registered'),
                      subtitle: Text('Sample activity · 15 minutes ago'),
                    ),
                  ],
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

class MetricCard extends StatelessWidget {
  const MetricCard(this.label, this.value, this.icon, {super.key});

  final String label;
  final String value;
  final IconData icon;

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);
    return Card(
      margin: EdgeInsets.zero,
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Icon(icon, color: theme.colorScheme.primary),
            const SizedBox(height: 12),
            Text(label, style: theme.textTheme.bodyMedium),
            const SizedBox(height: 4),
            Text(value, style: theme.textTheme.headlineSmall),
          ],
        ),
      ),
    );
  }
}
```

Run the application and resize its window. At phone widths, the navigation stays at the bottom. Once the window reaches 600 logical pixels, a rail appears on the left. At 840, it expands to show labels. The metric cards rearrange independently as their own content area changes.

### Why the dashboard content has a maximum width

On a large monitor, stretching cards and paragraphs indefinitely does not necessarily improve usability. `ConstrainedBox` limits the content area to 1280 logical pixels, while still letting it shrink on smaller windows. This is a design decision for this sample, not a Flutter requirement.

## 7. Prevent common responsive layout errors

### RenderFlex overflowed by pixels

A common Flutter layout failure occurs when a `Row` contains more content than its available width. For example, a long title and a trailing icon may not fit together.

```
// Fragile when the title is long.
Row(
  children: [
    Text(productName),
    const Icon(Icons.chevron_right),
  ],
)
```

Give the title a finite share of the available space:

```
Row(
  children: [
    Expanded(child: Text(productName)),
    const SizedBox(width: 8),
    const Icon(Icons.chevron_right),
  ],
)
```

If multiple buttons or tags should flow onto another line, use `Wrap` rather than trying to squeeze all of them into a `Row`.

### Expanded inside a scroll view

A vertical `SingleChildScrollView` gives its child unbounded space along the vertical axis. An `Expanded` inside a nested `Column` cannot calculate how to divide infinite remaining height. Use natural-height children, a bounded layout or an appropriate sliver structure instead.

### Fixed card heights and text scaling

Avoid specifying a fixed height when cards contain dynamic text. Longer translations, larger accessibility font settings and different font metrics can require more space. Let text wrap and verify the actual layout with accessibility settings enabled.

### Screen percentages everywhere

A card that is always 40% of the view width can become too narrow on phones and unnecessarily wide on desktops. Prefer constraints, maximum widths and layout changes over global scaling rules.

For more troubleshooting examples, see Flutter's [common errors guide](https://docs.flutter.dev/testing/common-errors).

## 8. Add responsive widget tests

Visual inspection is useful, but automated tests can catch regressions at the exact widths where navigation changes. Replace the generated `test/widget_test.dart` with the following:

```
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:responsive_dashboard/main.dart';

void main() {
  for (final width in [320.0, 390.0, 599.0, 600.0, 839.0,
    840.0, 1024.0, 1440.0]) {
    testWidgets('Navigation adapts at width $width', (tester) async {
      tester.view.devicePixelRatio = 1;
      tester.view.physicalSize = Size(width, 900);
      addTearDown(tester.view.resetDevicePixelRatio);
      addTearDown(tester.view.resetPhysicalSize);

      await tester.pumpWidget(const DashboardApp());
      await tester.pumpAndSettle();

      expect(find.byType(NavigationBar),
          width < 600 ? findsOneWidget : findsNothing);
      expect(find.byType(NavigationRail),
          width >= 600 ? findsOneWidget : findsNothing);
      if (width >= 600) {
        final rail = tester.widget<NavigationRail>(
          find.byType(NavigationRail),
        );
        expect(rail.extended, width >= 840);
      }
      expect(tester.takeException(), isNull);
    });
  }

  testWidgets('Selection survives a change in window size', (tester) async {
    tester.view.devicePixelRatio = 1;
    tester.view.physicalSize = const Size(390, 900);
    addTearDown(tester.view.resetDevicePixelRatio);
    addTearDown(tester.view.resetPhysicalSize);

    await tester.pumpWidget(const DashboardApp());
    await tester.tap(find.widgetWithText(NavigationDestination, 'Orders'));
    await tester.pumpAndSettle();

    tester.view.physicalSize = const Size(1024, 900);
    await tester.pumpAndSettle();

    expect(find.text('Orders page'), findsOneWidget);
    final rail = tester.widget<NavigationRail>(find.byType(NavigationRail));
    expect(rail.selectedIndex, 1);
    expect(tester.takeException(), isNull);
  });

  testWidgets('Cards reflow as available space increases', (tester) async {
    tester.view.devicePixelRatio = 1;
    tester.view.physicalSize = const Size(390, 900);
    addTearDown(tester.view.resetDevicePixelRatio);
    addTearDown(tester.view.resetPhysicalSize);

    await tester.pumpWidget(const DashboardApp());
    final first = find.byKey(const ValueKey('metric-0'));
    final second = find.byKey(const ValueKey('metric-1'));
    expect(tester.getTopLeft(second).dy,
        greaterThan(tester.getTopLeft(first).dy));

    tester.view.physicalSize = const Size(1440, 900);
    await tester.pumpAndSettle();
    expect(tester.getTopLeft(second).dy, tester.getTopLeft(first).dy);
    expect(tester.getTopLeft(second).dx,
        greaterThan(tester.getTopLeft(first).dx));
    expect(tester.takeException(), isNull);
  });
}
```

Run the tests:

```
flutter analyze
flutter test
```

These tests are designed to check breakpoint boundaries, selection retention, layout exceptions and card reflow. Setting the test device pixel ratio to 1 makes the supplied physical size equal to the logical size for these cases. The Flutter test APIs also allow you to reset the view configuration after each test.

Before shipping, extend the suite to cover short landscape windows, larger text sizes, right-to-left languages, keyboard visibility and real device safe areas. The sample is a layout tutorial, not a complete production dashboard.

## 9. Responsive Flutter production checklist

- Use window width for application-wide navigation decisions.
- Use local constraints for reusable components and content grids.
- Keep navigation selection and business logic separate from the layout.
- Check widths immediately below and above every breakpoint.
- Avoid rigid dimensions for dynamic text and controls.
- Test keyboard navigation, focus indicators and mouse interaction on desktop and web.
- Test accessibility text scaling and long translations.
- Use lazy lists or slivers for large datasets.
- Check resizing, split-screen modes and landscape orientations.
- Profile expensive screens using Flutter DevTools instead of assuming responsiveness implies good performance.

## Frequently asked questions

### How do I make a Flutter app responsive on different screen sizes?

Use `MediaQuery.sizeOf` for view-wide decisions and `LayoutBuilder` for components that respond to parent constraints. Combine those tools with flexible widgets, content-driven breakpoints and maximum widths. Test actual layouts at multiple widths instead of relying only on a device emulator preset.

### What is the difference between LayoutBuilder and MediaQuery in Flutter?

`MediaQuery` provides information about the app's view and its environment. `LayoutBuilder` receives the constraints that a parent passes to a widget. A narrow panel inside a wide desktop window is a good example of when local constraints matter more than the view width.

### What are the best Flutter responsive breakpoints?

600 and 840 logical pixels are useful initial thresholds for compact, medium and expanded layouts. Additional breakpoints depend on your content. There is no universal set of widths that works for every application.

### Do I need flutter\_screenutil or another responsive layout package?

No. Flutter's built-in layout widgets can implement responsive interfaces without extra dependencies. A package may be helpful when a team needs standardized design tokens or shared sizing conventions, but it does not replace understanding layout constraints.

### How can I fix RenderFlex overflow in Flutter?

Identify which axis overflows and which children consume too much space. In bounded rows, `Expanded` or `Flexible` can give text a finite width. For groups of controls, `Wrap` may be better. Use scrolling when the content is genuinely longer than the viewport, not as a blanket workaround.

### Is Flutter responsive design the same as adaptive design?

Responsive design changes how content fits in available space. Adaptive design also changes interaction patterns and components, such as using a navigation rail instead of a bottom bar. A cross-platform application often needs both.

## Conclusion

The most reliable Flutter responsive design strategy starts with the space that is actually available. Use window-level breakpoints for application structure, local constraints for content, and natural sizing for text. Keep the application's state independent of the visual layout so resizing a window does not become a disruptive navigation event.

The dashboard in this tutorial demonstrates that approach without relying on extra packages. You can apply the same architecture to admin panels, POS applications, e-commerce dashboards and other multi-platform interfaces.

If you are building a Flutter application that needs to work across mobile, tablet and desktop, [get in touch](https://akash.cloudemy.in/#contact) to discuss the architecture and implementation.

## Further reading

- [Flutter adaptive and responsive design](https://docs.flutter.dev/ui/adaptive-responsive)
- [Flutter adaptive layout tutorial](https://docs.flutter.dev/learn/pathway/tutorial/adaptive-layout)
- [Flutter common errors](https://docs.flutter.dev/testing/common-errors)
- [TestFlutterView API](https://api.flutter.dev/flutter/flutter_test/TestFlutterView-class.html)

