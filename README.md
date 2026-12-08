# Combine Examples

Four short demos of Apple's Combine framework in a UIKit app, plus a playground.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-16%2B-000000) ![Framework](https://img.shields.io/badge/Framework-Combine-0071E3)

## Demos

| # | Topic | What it shows |
| --- | --- | --- |
| 1 | Publishers and subscribers | Combines a password field and a terms switch with `CombineLatest` to validate a form |
| 2 | Subjects | A view model that sends events with `PassthroughSubject` and state with `CurrentValueSubject` |
| 3 | Networking | Loads posts from a REST API into a table view |
| 4 | Future and Promise | Wraps an image download in a `Future` and falls back to a placeholder on failure |

The playground covers `@Published` and `sink`.

```swift
cancellable = ImageProcessor()
    .process(imageUrl)
    .replaceError(with: placeholder)
    .receive(on: DispatchQueue.main)
    .assign(to: \.image, on: img)
```

## Getting started

```bash
git clone https://github.com/m7amdelbana/combine-examples.git
cd combine-examples
open "CombineExamples.xcodeproj"
```

Pick a simulator and press **⌘R**. To run on a device, choose your own team under **Signing & Capabilities**. Demos 3 and 4 need an internet connection. They use [JSONPlaceholder](https://jsonplaceholder.typicode.com) and [Lorem Picsum](https://picsum.photos).

## Project structure

```text
CombineExamples/
  Modules/Home/            List of demos
  Modules/ExampleOne…Four/ One folder per demo
  Playground/              Combine playground
  Utilities/               Loading view and table helpers
```

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
