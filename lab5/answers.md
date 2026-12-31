# Lab 5: UML Class Diagrams

## Step 1

```mermaid
classDiagram
    class Restaurant {
        -name: string
        -address: string
        +getName() string
    }
```

## Step 4

| Line | Underlined? Which symbol tells you? | The error message |
|---|---|---|
| (a) | Yes. `<<abstract>>` on `MenuItem`. | Cannot create an instance of an abstract class. |
| (b) | Yes. `#` (protected) on `category()`. | Property 'category' is protected and only accessible within class 'Dish' and its subclasses. |
| (c) | Yes. `-` (private) on `name` in `Customer`. | Property 'name' is private and only accessible within class 'Customer'. |

## Step 5

- (a) Yes. `0..*`, at the `Order` end: a customer may have zero orders.
- (b) No. `1`, at the `Customer` end: an order has exactly one customer.
- (c) Yes. `0..*`, at the `OrderLine` end: one menu item can be in many order lines.
- (d) No. `1`, at the `MenuItem` end: a line refers to exactly one menu item.

## Step 6

A list of `MenuItem`s has nowhere to store the quantity. Ordering two Thieboudienne would mean putting the same item in the list twice, which makes counting and changing quantities harder.

## Step 7

An order creates and owns its lines, so a line does not exist without its order. A menu item is not owned by a line: it stays on the menu and many lines can refer to it.

## Step 8

- (a) The code is not wrong. An association does not require a field on both sides. `Order` holds its `customer`, so the link exists.
- (b) The code and the diagram disagree for a short time: a new order has no lines. One change is to write `0..*` instead of `1..*` at the `OrderLine` end, which allows an order that is still being filled.

## Part B diagram

```mermaid
classDiagram
    direction TB
    class Trackable {
        <<interface>>
        +location() string
    }
    class Courier {
        -name: string
        -position: string
        +getName() string
        +moveTo(place: string) void
        +location() string
    }
    class DeliveryBike {
        -plate: string
        -gpsFix: string
        +location() string
    }
    class DeliveryZone {
        -name: string
        -couriers: Courier[]
        +getName() string
        +addCourier(courier: Courier) void
        +removeCourier(courier: Courier) boolean
        +firstAvailable() Courier
    }
    class Dispatcher {
        +assign(orderRef: string, zone: DeliveryZone) string
    }
    Trackable <|.. Courier
    Trackable <|.. DeliveryBike
    DeliveryZone "0..*" o-- "0..*" Courier
    Dispatcher ..> DeliveryZone
    Dispatcher ..> Courier
```

| Relationship | Line number in `dispatch.ts` | That line of code |
|---|---|---|
| `Courier` realizes `Trackable` | 5 | `class Courier implements Trackable {` |
| `DeliveryBike` realizes `Trackable` | 27 | `class DeliveryBike implements Trackable {` |
| `DeliveryZone` aggregates `Courier` | 43 | `private couriers: Courier[] = [];` |
| `Dispatcher` depends on `DeliveryZone` | 70 | `assign(orderRef: string, zone: DeliveryZone): string \| undefined {` |
| `Dispatcher` depends on `Courier` | 71 | `const courier = zone.firstAvailable();` |

## Step 10

Prediction 2:

```text
Moussa
undefined Moussa Médina
```

Question 5: `plateau.removeCourier(moussa)`, `medina.addCourier(moussa)` and `moussa.moveTo("Médina")` show it is wrong. The courier leaves one zone, joins another and keeps working. With composition the zone would own the courier, who could not exist outside it or move to another zone.

## Step 11

`Dispatcher` would need a field that keeps a `DeliveryZone`, for example `private zone: DeliveryZone`. Here the zone is only a parameter.

## Step 13

Prediction 3:

```text
6500 5000
26500 25000
```

Fatou's total changed because both orders hold the same `OrderLine` object. Changing its quantity through Awa's order also changes it in Fatou's order.

## Step 14

The claim that each line belongs to exactly one order is now false. `getLines()` hands the order's own lines **out**, so other code can keep and change them. `addExistingLine()` takes a line **in** that already belongs to another order.

## Step 16

The first test, **is-a**, already fails: a courier is not a kind of customer. Sharing a name and a phone number is not enough. I would draw `Courier` and `Customer` as separate classes, each with its own fields, or give both a composition to a small `ContactInfo` class.

## Step 17

```mermaid
classDiagram
    direction LR
    PromoCalculator ..> Order
    Menu "1" *-- "1..*" MenuSection
    MenuSection "0..*" o-- "0..*" MenuItem
    Restaurant "0..*" -- "0..*" Courier
```

| # | Relationship | Reason, in one sentence |
|---|---|---|
| 1 | Dependency | `PromoCalculator` reads the order in one method and keeps nothing. |
| 2 | Composition | The menu creates its sections, and a section means nothing outside it. |
| 3 | Aggregation | A section groups items that live on their own and can be in several sections. |
| 4 | Association | Restaurants and couriers are linked, many to many, and neither is a part of the other. |

## Part E — first draft

```mermaid
classDiagram
    direction TB
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
    }
    class Minibus
    class Taxi {
        -farePerKm: number
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: number
        -price: number
    }
    class FareCalculator {
        +computePrice(route: Route, stopsTravelled: number) number
    }
    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves
    Trip "0..*" --> "1" Driver
    Trip "0..*" --> "1" Vehicle
    Trip "0..*" --> "1" Route
    Trip "1" *-- "0..*" Ticket
    Route "0..*" o-- "2..*" Stop : ordered stops
    FareCalculator ..> Route
```

## Part E — final

```mermaid
classDiagram
    direction TB
    class Insurable {
        <<interface>>
        +insuranceExpiry() Date
    }
    class Vehicle {
        <<abstract>>
        -plateNumber: string
        -seatingCapacity: number
    }
    class Minibus
    class Taxi {
        -farePerKm: number
    }
    class Route {
        -name: string
    }
    class Stop {
        -name: string
    }
    class Driver {
        -name: string
        -licenceNumber: string
    }
    class Trip {
        -date: Date
    }
    class Ticket {
        -number: number
        -price: number
    }
    class FareCalculator {
        +computePrice(route: Route, stopsTravelled: number) number
    }
    Vehicle <|-- Minibus
    Vehicle <|-- Taxi
    Insurable <|.. Vehicle
    Insurable <|.. Driver
    Minibus "0..*" --> "1" Route : serves
    Trip "0..*" --> "1" Driver
    Trip "0..*" --> "1" Vehicle
    Trip "0..*" --> "1" Route
    Trip "1" *-- "0..*" Ticket
    Route "0..*" o-- "2..*" Stop : ordered stops
    FareCalculator ..> Route
```

| Classes | Relationship | Requirement sentence that justifies it |
|---|---|---|
| `Minibus`, `Vehicle` | Generalization | "Each vehicle is either a minibus … or a taxi" |
| `Taxi`, `Vehicle` | Generalization | "Each vehicle is either a minibus … or a taxi" |
| `Vehicle`, `Insurable` | Realization | "Vehicles and drivers must both be able to report `insuranceExpiry()`" |
| `Driver`, `Insurable` | Realization | "They are not the same kind of thing." |
| `Minibus`, `Route` | Association | "a minibus (which serves one fixed route)" |
| `Trip`, `Driver` | Association | "A trip records a date, the driver, the vehicle and the route." |
| `Trip`, `Vehicle` | Association | "A driver makes many trips, and so does a vehicle." |
| `Trip`, `Route` | Association | "A trip records … the route." |
| `Trip`, `Ticket` | Composition | "belongs to exactly one trip, and means nothing without it" |
| `Route`, `Stop` | Aggregation | "The same stop … is used by several routes." |
| `FareCalculator`, `Route` | Dependency | "computes a ticket price from a route … It keeps nothing." |

- (a) The hardest choice was between composition and aggregation for `Route` and `Stop`. A route is made of stops, but one stop is shared by several routes, so the route cannot own it: aggregation.
- (b) I changed nothing between the two versions. I checked every requirement sentence against a line or a box, that every association has two multiplicities, that the only filled diamond is on a part that is not shared, and that `FareCalculator` has only a dependency.
