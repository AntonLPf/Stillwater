# Stillwater

XCUITest helpers that act only when the screen holds still.

UI tests usually fail in one of two ways. They wait too long, because XCTest's
`waitForExistence(timeout:)` checks about once a second even when the element is already there.
Or they act too soon, tapping a button in a sheet that is still sliding. Stillwater fixes both,
and gives every app the same base test case.

In the app Stillwater came from, that one-second floor was about 40% of a UI test run.

```swift
import Stillwater
import XCTest

final class CheckoutUITests: AppUITestCase {
    func testPay() {
        launch()
        app.buttons["cart.checkout"].tap()

        let pay = app.buttons["checkout.pay"]
        XCTAssertTrue(pay.waitUntilExists(timeout: 5)) // Returns as soon as it is there.
        pay.tapWhenSettled()                           // Waits for the sheet to stop moving.

        XCTAssertTrue(pay.waitUntilGone(timeout: 5))
    }
}
```

## Install

In Xcode, choose **File > Add Package Dependencies**, enter
`https://github.com/AntonLPf/Stillwater.git`, and add the library to your **UI test target** only,
not your app.

## Use it

Subclass `StillwaterCase` once per app:

```swift
class AppUITestCase: StillwaterCase {
    override var launchArguments: [String] { ["-demo", "-AppleLanguages", "(en)"] }

    override func waitUntilReady() {
        XCTAssertTrue(app.navigationBars["Home"].waitUntilExists(timeout: 10))
    }
}
```

`launch()` starts the app and calls `waitUntilReady()`. `launch(extraArguments:)` adds arguments
for one test.

> [!IMPORTANT]
> Override `setUpWithError()`, not `setUp() async`. With the async one, every failed assertion
> ends the test runner's process and the run restarts. The tests can still look green; only the
> log says `Restarting after unexpected exit`.

## What is in it

| Helper | What it does |
| --- | --- |
| `waitUntilExists(timeout:)` | Checks at once, then every tenth of a second. |
| `waitUntilGone(timeout:)` | The same, until the element is gone. |
| `waitUntilSettled(timeout:)` | Waits until the element's frame is the same on two checks in a row. |
| `tapWhenSettled()` | Taps once the element holds still, or after two seconds as it is. |
| `[a, b].firstToExist(timeout:)` | Waits once for whichever query matches, for a control that changes type between systems. |
| `typeText(_:into:)` | Types, then waits for the keyboard to stand still. |
| `settledKeyboard(timeout:)` | The keyboard once it holds still, or nil. |
| `dismissKeyboard()` | Closes the keyboard, with a fallback for iPad on iOS 27. Override `keyboardDismissKeys` for other key names. |
| `canTapKey(_:)` | Says no instead of failing when a key reports a frame off screen. |
| `auditAccessibility(for:ignoring:)` | Runs the system audit, with a filter for issues you accept. |
| `query.matching(identifier:label:)` | Picks one of several rows that share an identifier. |

## Run tests the same way everywhere

`scripts/ios-test` is a command for any iOS project, separate from the package. Link it onto your
`PATH` once:

```bash
ln -s "$PWD/scripts/ios-test" /usr/local/bin/ios-test
```

Put the settings in `.ios-test` at the root of each project:

```
PROJECT=App.xcodeproj
SCHEME=App
UI_TESTS=AppUITests
UNIT_TESTS=AppTests
```

Then run it there:

| Command | What it runs |
| --- | --- |
| `ios-test quick` | The UI tests on one iPhone. |
| `ios-test close` | All tests on an iPhone and an iPad on the newest iOS that has both. |
| `ios-test release` | The same, and every simulator in `RELEASE_SIMULATORS`. |

Add `--only Target/Class/test` for one test, more than once for several. A target's name alone runs
all of that target, so `ios-test quick --only AppTests` runs the unit tests without the UI tests.
Add `--iterations 3` to run each test three times: one failure among them fails the test.

It picks the simulators, runs them in pairs, keeps the full logs and a result bundle for each
run in `test-logs/`, and prints a table of tests, counted from the bundle. It fails if the test
runner restarted or no test ran, which `xcodebuild` reports as success. `ios-test --help` lists the
rest.

Tests can pass while the compiler warns, and the warnings then pile up unseen. Every run lists the
warnings in the project's own files, those inside macros such as `#expect` included. `close` and
`release` build from clean and fail on any. `quick` builds only what changed, so it lists the
warnings of the files it compiled, and does not fail on them. A package built from outside the
project is left out: its warnings are not the project's to fix.

A simulator keeps its text size, appearance, and contrast after a person or another project changes
them, so `ios-test` puts them back to the system's defaults before the tests, and prints any setting
it changes.

A simulator also goes on working for minutes after it says it has booted, so `ios-test` boots one at
a time and waits for the Mac to settle after each, for up to 12 minutes, except on CI. A simulator
that was already up starts at once. A pair that a run booted shuts down before the next pair starts,
so a release does not leave every simulator up at the same time.

Two runs on one simulator take the app's focus from each other, and the test runner restarts. So
`ios-test` does not start tests on a simulator that another `xcodebuild` names in its arguments,
whether that run came through `ios-test` or straight through `xcodebuild test`. It prints the other
run's process id and project, and takes a free iPhone or iPad on the same iOS instead. A simulator
given with `--simulator` it never swaps, and one from `RELEASE_SIMULATORS` only for the same model:
it waits for it, up to an hour, and then fails. If another run comes to the simulator during the
tests and they fail, the table names that run.

## Requirements

iOS 18 or later, and Swift 6 tools (Xcode 16 or later). Developed with Xcode 27.2, and tested on
iPhone and iPad simulators with iOS 18.5, 26.2, and 27.0.

## Example

`Example/` is a small app with UI tests for every helper. Open
`Example/StillwaterExample.xcodeproj`, or run everything with:

```bash
scripts/test.sh
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT. See [LICENSE](LICENSE).
