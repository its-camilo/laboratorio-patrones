# laboratorio-patrones

Design pattern lab for the Software Engineering II course (Universidad Nacional de Colombia, 2026-II, group 2). Student: Camilo Alejandro Lagos Malaver. Instructor: Ing. Liliana Olarte.

Each pattern is a small, self-contained Python script with a small example scenario. Each script has a matching `*_salida.txt` file containing the terminal output captured from running it. Code comments and output are in Spanish.

## Run

```bash
python 01_builder.py
```

Replace the file name with any script below. The scripts use only the Python standard library (no `requirements` file is present).

## Patterns

| # | Pattern | Type | Example in the script |
|---|---------|------|-----------------------|
| 01 | Builder | Creational | `CoffeeBuilder` assembles a `Coffee` (size, milk, sugar, extras) step by step. |
| 02 | Prototype | Creational | `PromoBanner.clone()` creates copies with `copy.deepcopy`. |
| 03 | Singleton | Creational | `AppConfig` returns the same instance on every construction (`__new__`). |
| 04 | Factory Method | Creational | `WonkaFactory` creates `ChocolateBar`, `FizzyLiftingDrink` and `EverlastingGobstopper`, each implementing `prepare()`. |
| 05 | Adapter | Structural | `LegacyPaymentAdapter` exposes a legacy gateway (`make_payment` in cents) through the `PaymentProcessor.pay` interface. |
| 06 | Decorator | Structural | `SMSDecorator` and `SlackDecorator` wrap an `EmailNotifier` to add channels. |
| 07 | Facade | Structural | `HomeTheaterFacade` hides `Projector`, `SoundSystem` and `StreamingPlayer` behind one interface. |
| 08 | Composite | Structural | `File` and `Folder` share `FileSystemItem.get_size()`, so folders compute their size recursively. |
| 09 | Strategy | Behavioral | `Cart` applies an interchangeable `DiscountStrategy` (none, student, employee, VIP). |
| 10 | Observer | Behavioral | `Channel` notifies `EmailSubscriber` and `MobileSubscriber` objects about a video. |
| 11 | Command | Behavioral | `TurnOnCommand` and `TurnOffCommand` with `undo()`, invoked through `RemoteControl`, act on a `Light`. |
| 12 | Template Method | Behavioral | `Report.generate()` fixes the order header, body, footer; `TextReport` and `HTMLReport` fill in the steps. |
| 13 | State | Behavioral | `Order` moves through `Pending`, `Paid`, `Shipped` and `Delivered`; invalid actions print a message. |

## Structure

- `NN_<pattern>.py`: implementation and demo for each pattern
- `NN_<pattern>_salida.txt`: captured output of that script
