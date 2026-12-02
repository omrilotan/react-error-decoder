# CHANGELOG

## 2.3.9

- Add 613-617, 668, 672, 673

## 2.3.8

- Add 666, 669

## 2.3.7

- Add 612

## 2.3.6

- Add 609-611

## 2.3.5

- Add 608. Update 603

## 2.3.4

- Add 602-607

## 2.3.3

- Add 600, 601

## 2.3.2

- Add 599

## 2.3.1

- Add 598

## 2.3.0

- Can accept the "Error: " prefix in the minified error message (e.g. "Error: Minified React error #130; visit https://reactjs.org/docs/error-decoder.html?invariant=130&args[]=undefined&args[]= for the full message or use the non-minified dev environment for full errors and additional helpful warnings.")
- Add 594-597

## 2.2.2

- Add 584-593

## 2.2.1

- Support case insensitive minified error message (e.g. "Minified React error" or "minified react error")

## 2.2.0

- Support [react dev format with invariant number in URL path](https://github.com/facebook/react/commit/b3003047101b4c7a643788a8faf576f7e370fb45) (e.g. https://react.dev/errors/123) in addition to query param in older links

## 2.1.14

- Add 582, 583

## 2.1.13

- Phrasing update for 485

## 2.1.12

- Internal changes (No user-facing changes)
  - Strongly type "collection".
  - Add descriptions to return keys of `decode.details` function.

## 2.1.11

- Add 571-581

## 2.1.10

- Add 567-570

## 2.1.9

- Phrasing update for 566

## 2.1.8

- Add 566

## 2.1.7

- Add 564, 565

## 2.1.6

- Add 562, 563

## 2.1.5

- Add 561

## 2.1.4

- Add 552-560

## 2.1.3

- Add 545-551

## 2.1.2

- Add 544

## 2.1.1

- Add 542, 543

## 2.1.0

- Use native URL class available in the environment instead of importing from `node:url` module

## 2.0.10

- Add 541
- Rephrase some error messages

## 2.0.9

- Add 530-540

## 2.0.8

- Add: 530
- Update error messages

## 2.0.7

- Add: 510-529
- Update existing error messages

## 2.0.6

- Add: 501-509
- Update lots of already existing error messages (phrasing, typos, links, etc.)

## 2.0.5

- Update list source
- Add: 477-500

## 2.0.4

- Add: 476

## 2.0.3

- Update: 375, 444
- Add: 466-475

## 2.0.2

- Add: 461-465
- One phrasing update (440)

## 2.0.1

- Add: 456-460
- Some phrasing updates

## 2.0.0

### Breaking change

- Use named imports instead of default (`import { decode } from 'react-error-decoder'`)
- Introduce ESM and CJS builds

#### Migration

CommonJS

```diff
- const decode = require('react-error-decoder');
+ const { decode } = require('react-error-decoder');
```

ESM

```diff
- import decode from 'react-error-decoder';
+ import { decode } from 'react-error-decoder';
```

## 1.1.5 2022-10-17

### Update error dictionary

- Add: 441-455

## 1.1.4 2022-09-19

### Update error dictionary

- Add: 436-440

## 1.1.3 2022-07-27

### Update error dictionary

- Add: 434, 435

## 1.1.2 2022-06-07

### Update error dictionary

- Add: 432, 433

## 1.1.1 2022-03-17

### Update error dictionary

- Modify: 355, 418
- Add: 419-431

## 1.1.0 2022-01-10

### Add ability to get error details: url and invariant number

```js
decode.details(...)
```

### Update error dictionary

- Add: 418

## 1.0.0 2021-10-12

### Update error dictionary

- Remove: 291, 296
- Update: 350, 365
- Add: 385-417

## 0.1.0 2021-01-18

### Decode React minified error message
