## The what
TypeScript interfaces for schemas available on schema.org.

## The why
The biggest blocker to code-reuse is differences in data schema in individual projects. There's a need for one central repository of well done schema on different business entities. schema.org is a collaborative effort by major search engines to capture this common knowledge.

This package is designed to offer the same knowledge as TypeScript definitions so that it's easy for different teams to work together. This packages helps different components written by diverse authors to **communicate in common terms**.

## Installation

`yarn add -D @caap-store/schemas`

or 

`npm install --save-dev @caap-store/schemas`


## Requirements

`typescript`

I tested with `"typescript": "^4.2.3"`

## How to use

```
import { Car } from "@caap-store/schemas";

const exampleCar:Car = {
    name: "2019 Volvo S60 MOMENTUM S60 T6 AWD",
    manufacturer: "Volv",
    model: "S60 T6 AWD",
    vehicleInteriorColor: "silver",
    color: "blue",
    mileageFromOdometer: {
        unitText: "kms",
        value: 12345,
    },
    bodyType: "Sedan",
    driveWheelConfiguration: "AllWheelDriveConfiguration",
}
```

Every property in the default interfaces is optional. You can extend the parent interface to create more rigid types for your project.

## Interface documentation

Documentation on individual interfaces can be found at https://Schema.org/\<Interface-Name\>. Also viewable on hover in VS Code.


### To-do

Matching schema.org [versions](https://github.com/schemaorg/schemaorg/blob/main/versions.json) with this package versions.