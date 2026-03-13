# d2-autogen-forms. Data Entry custom forms on steroids.

## General information

d2-autogen-forms is a tool that generates custom forms for datasets. It is developed using [d2-autogen-forms](https://github.com/EyeSeeTea/d2-autogen-forms). The DHIS2 data entry app provides a default view for users to collect information for different datasets. However, users can add any custom form (in valid HTML, CSS, and JS) and modify the default view. This allows users to tailor the data entry app to their specific needs.

## How it works

Dataset forms are customized using configurations saved to the data store. The configurations can be made based on the following metadata for each data set:

- `dataSets`
- `dataElements`
- `categoryCombinations`
- `categoryOptions`

An example:

```json
{
  "categoryOptions": {
    "CATEGORY_OPTION_CODE_1": { "visible": false }
  },

  "categoryCombinations": {
    "CC_CODE1": {
      "viewType": "shortName"
    }
  },

  "dataElements": {
    "DE_CODE1": {
      "selection": {
        "isMultiple": true,
        "optionSet": {
          "code": "OPTION1_CODE"
        }
      }
    }
  },

  "dataSets": {
    "DS1_CODE": {
      "viewType": "table",
      "tabs": {
        "active": true,
        "order": 1.2
      }
    },
    "DS2_CODE": {
      "viewType": "grid",
      "sections": {
        "SECTION1_CODE": {
          "viewType": "table",
          "texts": {
            "header": "<h2>Section header from dataStore</h2>",
            "footer": "<h3>Section footer from dataStore</h3>"
          }
        }
      },
      "texts": {
        "footer": {
          "code": "MAL-ADP-CF-FTR"
        },
        "header": {
          "code": "MAL-ADP-CF-HDR"
        }
      }
    },
    "DS3_CODE": {
      "viewType": "grid",
      "sections": {
        "SECTION2_CODE": {
          "viewType": "grid-with-periods",
          "toggle": {
            "type": "dataElement",
            "code": "CODE_OF_DATA_ELEMENT"
          },
          "periods": {
            "type": "relative-interval",
            "endOffset": 0,
            "startOffset": -2
          }
        }
      }
    }
  }
}
```

### Category combination customizations

Configures how category combinations are displayed in the form.

| Property   | Type                                      | Description                                                                  |
| ---------- | ----------------------------------------- | ---------------------------------------------------------------------------- |
| `viewType` | `"name"` \| `"shortName"` \| `"formName"` | Determines what naming property to use when displaying category combinations |

```json
{
  "categoryCombinations": {
    "CC_AGE_SEX": {
      "viewType": "shortName"
    },
    "CC_FACILITY_TYPE": {
      "viewType": "formName"
    }
  }
}
```

where `CC_AGE_SEX` and `CC_FACILITY_TYPE` are the codes of the category combinations to be configured.

### Category option customizations

Controls visibility and behavior of category option within the form.

| Property  | Type      | Description                                                                                                                                  |
| --------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `visible` | `boolean` | Determines whether this category option should be displayed in the form. When set to `false`, the category option will be hidden from users. |

```json
{
  "categoryOptions": {
    "CO_MALE": {
      "visible": true
    },
    "CO_UNKNOWN": {
      "visible": false
    }
  }
}
```

where `CO_MALE` and `CO_UNKNOWN` are the category option codes being configured.

### Data element customizations

Configures individual data elements including validation rules, display options, and input widgets.

| Property          | Description                                                                                                                                                        | Type                                      |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------- |
| `disabled`        | When `true`, disables the data element, preventing user input.                                                                                                     | `boolean`                                 |
| `disableComments` | When `true`, disables the ability to add comments to this data element. Useful for data elements where narrative context is not needed.                            | `boolean`                                 |
| `mirrorFrom`      | References another data element by code to mirror its value in read-only mode. Useful for displaying the same data in multiple locations.                          | `string` (data element code)              |
| `rules`           | Defines conditional visibility, disabled state, enabled state, delete, or clear rules based on data element values. Rules can use single conditions or multiple conditions with an "option" type. | See [Rules Config](#rules-config)         |
| `selection`       | Configures custom option sets and input widgets for data element value selection.                                                                                  | See [Selection Config](#selection-config) |
| `texts`           | Customizes text labels for the data element using constants or direct strings. Can override header, footer, name, rowTotals, and totals labels.                    | See [Texts Config](#texts-example)        |

#### Rules Config

A data element rule can have multiple types:

- `disabled` - Disables the data element based on conditions
- `enabled` - Enables the data element based on conditions (opposite of disabled)
- `visible` - Shows/hides the data element based on conditions
- `delete` - Deletes data values in OTHER data elements when a value-based condition is met
- `clear` - Clears the data element's own value when a state-based condition is met (e.g., when disabled)

**Single Condition rule config:**

```json
{
  "dataElements": {
    "DATA_ELEMENT_CODE": {
      "rules": {
        "disabled": {
          "dataElements": ["DATA_ELEMENT_CODE_1", "DATA_ELEMENT_CODE_2"],
          "condition": "false",
          "type": "dataElements"
        },
        "visible": {
          "dataElements": ["DATA_ELEMENT_CODE_3"],
          "condition": "true",
          "type": "dataElements"
        }
      }
    }
  }
}
```

In the config above, we have a `disabled` rule and a `visible` rule for a data element with code `DATA_ELEMENT_CODE`. The `rules` config above is basically doing this:

- When the value of the dataElement `DATA_ELEMENT_CODE` is equal to `false`, the data elements `DATA_ELEMENT_CODE_1` and `DATA_ELEMENT_CODE_2` will be disabled.
- When the value of `DATA_ELEMENT_CODE` is equal to false, the data element with code `DATA_ELEMENT_CODE` is hidden.

**Multiple Condition rule config:**
We can also apply rules based on options in the data element:

```
{
  "dataElements": {
    "DATA_ELEMENT_CODE": {
      "rules": {
        "disabled": {
          "conditions": [
            {
              "condition": "OPTION_CODE_1",
              "dataElements": ["DATA_ELEMENT_1", "DATA_ELEMENT_2"]
            },
            {
              "condition": "OPTION_CODE_2",
              "dataElements": ["DATA_ELEMENT_1"]
            }
          ],
          "type": "option"
        }
      }
    }
  }
}
```

where `OPTION_CODE_1` and `OPTION_CODE_2` are the values of the codes of the options in the option set.

This config operates as follows:

- When the data value of `DATA_ELEMENT_CODE` is `OPTION_CODE_1`, `DATA_ELEMENT_1` and `DATA_ELEMENT_2` will be disabled.
- Similarly, when the data value of `DATA_ELEMENT_CODE` is `OPTION_CODE_2`, only `DATA_ELEMENT_1` disabled.

Rule conditions can be boolean values wrapped in a string or calculations _(as shown above)_, for example: "< 80", "!== 20". This is the list of supported operators:

- Less than: <
- Greater than: >
- Less than or equal to: <=
- Greater than or equal to: >=
- Not equal: !=, !==
- Equal: ==, ===

**State Condition rule config:**

Rules can also be based on the state of the data element itself (e.g., whether it is disabled):

```json
{
  "dataElements": {
    "DATA_ELEMENT_CODE": {
      "rules": {
        "clear": {
          "type": "state",
          "condition": "disabled"
        }
      }
    }
  }
}
```

In this example, when `DATA_ELEMENT_CODE` enters a disabled state (through a `disabled` rule or other means), its own data value will be automatically cleared. This is useful for ensuring that disabled fields don't retain stale data.

**Delete Rule:**

The `delete` rule automatically removes data values in OTHER data elements when a value-based condition is met:

```json
{
  "dataElements": {
    "DATA_ELEMENT_CODE": {
      "rules": {
        "delete": {
          "dataElements": ["DATA_ELEMENT_TO_DELETE"],
          "condition": "false",
          "type": "dataElements"
        }
      }
    }
  }
}
```

When the value of `DATA_ELEMENT_CODE` equals `false`, the data value for `DATA_ELEMENT_TO_DELETE` will be automatically deleted. Unlike `clear`, `delete` affects other data elements, not the element where the rule is defined.

**Clear Rule:**

The `clear` rule is specifically for state-based conditions and clears the element's own value:

```json
{
  "dataElements": {
    "DATA_ELEMENT_CODE": {
      "rules": {
        "clear": {
          "type": "state",
          "condition": "disabled"
        }
      }
    }
  }
}
```

This will clear the data value of `DATA_ELEMENT_CODE` when it enters a disabled state. The key difference from `delete` is that `clear` uses state conditions (not value conditions) and affects the same element (not other elements).

#### Selection Config

| Property     | Description                                                                                                                                                             | Type                                             |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| `optionSet`  | References a DHIS2 option set by code to provide selection choices. The option set must exist in DHIS2.                                                                 | `{ "code": "OPTION_SET_CODE" }`                  |
| `isMultiple` | Allows multiple values to be selected when `true`. Single selection when `false`.                                                                                       | `boolean`                                        |
| `widget`     | Specifies the UI widget for value selection. `dropdown` shows a select menu, `radio` shows radio buttons, `sourceType` is a specialized widget.                         | `"dropdown"` \| `"radio"` \| `"sourceType"`      |
| `visible`    | Conditionally shows/hides this data element based on another data element's value. The element is visible only when the specified data element has the specified value. | `{ "dataElementCode": "DE_CODE", "value": "0" }` |

#### Texts Config

The data element form name can be customized using the config. They can either be stored as strings or referenced from a constant that stores the string.

| Property | Type                           | Description                                                     |
| -------- | ------------------------------ | --------------------------------------------------------------- |
| `name`   | `string` \| `{ code: string }` | Display name for the data element, overriding the default name. |

```json
{
  "texts": {
    "name": {
      "code": "DATA_ELEMENT_LABEL_CONSTANT_CODE"
    }
  }
}
```

#### Mirror From

The `mirrorFrom` property allows a data element to display the value from another data element in read-only mode. This is useful when you need to display the same data in multiple locations within a form, but keeping only the original data element editable.

Example configuration:

```json
{
  "dataElements": {
    "DATA_ELEMENT_DISPLAY": {
      "mirrorFrom": "DATA_ELEMENT_SOURCE"
    }
  }
}
```

In this example, `DATA_ELEMENT_DISPLAY` will always show the value from `DATA_ELEMENT_SOURCE`, and users will not be able to edit or comment the mirrored value. When the source value changes, the mirrored value updates automatically.

##### Constants

Constants are DHIS2 constant objects that store reusable text values. They are referenced in configurations using `{ "code": "CONSTANT_CODE" }` syntax. The system automatically resolves these references to their `displayDescription` values.

**Benefits:**

- Centralized text management
- Multilingual support through DHIS2's translation system
- Easier maintenance and consistency across forms

### Data set customizations

This is the most comprehensive configuration section, controlling dataset-level and section-level behavior including view types, calculations, and complex UI features.

| Property          | Description                                                                             | Type                                                  |
| ----------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| `customCss`       | [Custom CSS](#custom-css) styles to apply to the entire dataset form.                                 | `string`                                              |
| `disableComments` | Disables comments for all sections in this dataset unless overridden at section level.  | `boolean`                                             |
| `rules`           | Dataset-level rules for displaying warnings or blocking entry based on conditions.      | See [Data Form Rules config](#data-form-rules)        |
| `sections`        | Section-specific configurations keyed by section code.                                  | See [Sections Configuration](#sections-configuration) |
| `showIndex`       | Shows index numbers based on tab and section order. Can be overridden at section level. | See [showIndex config](#show-index)                   |
| `showNavigation`  | Displays a Previous/Next navigation bar below tabbed sections. _Since v1.4.0._         | See [Tab Navigation config](#tab-navigation)          |
| `texts`           | Dataset-level text customizations (header, footer, etc.).                               | See [Texts config](#texts-configuration)              |
| `viewType`        | Default view type for all sections. Can be overridden per section.                      | See [View Types config](#view-types).                 |

#### View Types

| View Type                       | Description                                          | Use Case                                  |
| ------------------------------- | ---------------------------------------------------- | ----------------------------------------- |
| `"table"`                       | Standard tabular layout with rows and columns        | General data entry forms                  |
| `"grid"`                        | Grid layout optimized for matrix-style data          | Cross-tabulated data                      |
| `"grid-with-totals"`            | Grid with automatic total calculations               | Data requiring row/column totals          |
| `"grid-with-combos"`            | Grid displaying category combinations                | Disaggregated data by multiple dimensions |
| `"grid-with-cat-option-combos"` | Grid with category option combinations               | Age/sex disaggregation                    |
| `"grid-disaggregated-cocs"`     | Grid with fully disaggregated category option combos | Complex multi-dimensional data            |
| `"matrix-grid"`                 | Matrix-style grid layout                             | Cross-classification data                 |
| `"grid-with-periods"`           | Grid with multiple period columns                    | Time series data entry                    |
| `"grid-with-subnational-ous"`   | Grid with sub-national organization units            | Regional/district-level data              |
| `"grid-indicators-calculated"`  | Grid with calculated indicators and virtual columns  | Indicator calculation forms               |


##### View mode: Table

```
  viewType: "table"
```

Data elements will be shown in the first column and the value in the second.

An example, a section with data elements:

    -   `ITNs - Policy`
    -   `ITNs - Implemented`

This will create this table:

```
                   |                |
ITNs - Policy      |                |
ITNs - Implemented |                |
```

##### View mode: Grid

```
  viewType: "grid"
```

Data elements will by grouped by rows and columns using **formName**/**name** and `" - "` as a separator of subsection / data element.

An example, a section with data elements:

    -   `ITNs - Basic - Written Policy`
    -   `ITNs - Basic - Policy Implemented`
    -   `ITNs - Extended - Written Policy`
    -   `ITNs - Extended - Policy Implemented`

This will create this table:

```
                | Written Policy | Policy Implemented |
ITNs - Basic    |                |                    |
ITNs - Extended |                |                    |
```

NOTE: In this special case, the section processor detects if all the data elements are indexed and groups them accordingly. An example:

Data elements:

    - `MAL - Compound name (1)`
    - `MAL - Compound name (2)`
    - `MAL - Compound symbol (1)`
    - `MAL - Compound symbol (2)`

Output:

```
   #   | Compound name | Compound symbol
   1   |               |
   2   |               |
```

##### View mode: Grid with periods

```
  viewType: "grid-with-periods"
```

Data elements will by grouped by rows and subrows using **formName**/**name** and `" - "` as a separator of subsections.

An example, a section with data elements:

    -   `ITNs - Basic`
    -   `ITNs - Extended - Written Policy`
    -   `ITNs - Extended - Policy Implemented`
    -   `ITNs - Extended - Policy Extra`

And having a configuration in the dataStore:

```json
{
  "SECTION_CODE": {
    "viewType": "grid-with-periods",
    "periods": {
      "type": "relative-interval",
      "endOffset": 0,
      "startOffset": -2
    }
  }
}
```

And rendering a data entry for 2022, will create this table for interval `[2022-2 .. 2022+0]`:

```
                                       |  2020  |  2021  |  2022   |
--------------------------------------------------------------------
ITNs - Basic                           |        |        |         |
                 | Written Policy      |        |        |         |
ITNs - Extended  | Policy Implemented  |        |        |         |
                 | Policy Extra        |        |        |         |
```

##### View mode: Grid with totals

```
  viewType: "grid-with-totals"
```

This view type renders the table of data elements with cells that have the calculated total for each column. The configuration in sections with `grid-with-totals` view type must also include a `calculateTotals` object. In `calculateTotals`, each data element that that is used in the calculations is defined as follows:

```
  "calculateTotals": {
    "DE_CODE": {
      "disabled": false,
      "totalDeCode": "DE_CODE_TOTAL"
    },
    "DE_CODE_TOTAL": {
      "disabled": true,
    }
  }
```

where `DE_CODE` is any data element that will be added to make the total and `DE_CODE_TOTAL` is any data element that represents the total value. Data entry cells containing the total data elements are disabled.

For example, we could have a section with these data elements with category option combos:
Data element Category option combos - ITNs - Extended [Public, Private, Community, Combined] - ITNs - Total [default] - ITNs - Basic [default] - Policy - Extended [Public, Private, Community, Combined] - Policy - Total [default] - Policy - Basic [default]

This view type will then create this table:

                                           |                   Extended                      |
                        |      Basic       |  Public  |  Private  |  Combined  |  Community  |  Total
    ----------------------------------------------------------------------------------------------------
    ITNs                |                  |          |           |            |             |
    Policy              |                  |          |           |            |             |

##### View mode: Grid with combos

```
  viewType: "grid-with-combos"
```

In this view type, the category option combos are represented as the rows in the table and the data elements are represented as the columns (headers). For example, if we have a section with these data elements and corresponding category option combos:

        Data element                                Category option combos
    - ITNs - Basic                            [Public, Private, Community, Combined]
    - ITNs - Extended                         [Public, Private, Community, Combined]
    - ITNs - Policy                           [Public, Private, Community, Combined]

This view type will create this table:

                          |              ITNs                 |
                          |  Basic   |  Extended |   Policy   |
      ----------------------------------------------------------------------------
        Public            |          |           |            |
        Private           |          |           |            |
        Community         |          |           |            |
        Combined          |          |           |            |

##### View mode: Grid with category option combos

```
  viewType: "grid-with-cat-option-combos"
```

This is the default data entry form, where the data elements and category option combinations.

An example for section ITNs:  
 Data element Category option combos - ITNs - Basic [Public, Private, Community, Combined] - ITNs - Extended - Written Policy [Public, Private, Community, Combined] - ITNs - Extended - Policy Implemented [Public, Private, Community, Combined] - ITNs - Extended - Policy Extra [Public, Private, Community, Combined, default]

    This will create this table:

                                           |  Public  |  Private  |  Combined  |  Community  |  default
    ----------------------------------------------------------------------------------------------------
    ITNs - Basic                           |          |           |            |             |
                     | Written Policy      |          |           |            |             |
    ITNs - Extended  | Policy Implemented  |          |           |            |             |
                     | Policy Extra        |          |           |            |             |

##### View mode: Disaggregated category option combos grid

```
  viewType: "disaggregated-cocs-grid"
```

In this view type, sections with disaggregated data elements are converted into a grid format with one category represented in the columns and the other in the rows.

For example, if we have a section with these data elements and corresponding categories category option combos:

    Data element                                        Categories                                      Category option combos
    ITNs - By age group and gender                      Age group => [0-12, 12-18, 18-24, 25-49, 50+]   "0-12, Male", "0-12, Female", "12-18, Male", "12-18, Female", "18-24, Male", "18-24, Female", "25-49, Male", "25-49, Female", "50+, Male", "50+, Female"
                                                        Gender => [Male, Female]
    ITNs - By age group and gender (Policy Extra)       Age group => [0-12, 12-18, 18-24, 25-49, 50+]   "0-12, Male", "0-12, Female", "12-18, Male", "12-18, Female", "18-24, Male", "18-24, Female", "25-49, Male", "25-49, Female", "50+, Male", "50+, Female"
                                                      Gender => [Male, Female]

The grouping will be done with the separator (", ").
This will create this table:

```
            |   ITNs - By age group and gender                        |  ITNs - By age group and gender (Policy Extra)
    ---------------------------------------------------------------------------------------------------------------------------
            |   0-12    |   12-18   |   18-24   |   25-49   |   50+   |   0-12   |   12-18   |   18-24   |   25-49   |   50+   |
    ---------------------------------------------------------------------------------------------------------------------------|
    Female  |           |           |           |           |         |          |           |           |           |         |
    Male    |           |           |           |           |         |          |           |           |           |         |
```

##### View mode: Grid with subnational OUs

```
  viewType: "grid-with-subnational-ous"
```

##### View mode: Matrix Grid

```
  viewType: "matrix-grid"
```

#### Data Form Rules

Dataset-level rules allow you to display warnings or block data entry based on conditions such as the selected period. This is useful for preventing data entry during specific time periods or displaying important messages to users.

**Configuration:**

```json
{
  "dataSets": {
    "DATASET_CODE": {
      "rules": [
        {
          "conditions": {
            "periodIn": ["2024", "202401", "2024Q1"]
          },
          "action": {
            "type": "displayWarning",
            "text": "Warning: Data entry is restricted for this period.",
            "blockEntry": true
          }
        }
      ]
    }
  }
}
```

| Property                 | Type                           | Description                                                              |
| ------------------------ | ------------------------------ | ------------------------------------------------------------------------ |
| `conditions.periodIn`    | `string[]`                     | Array of period IDs where this rule applies                              |
| `action.type`            | `"displayWarning"`             | Type of action (currently only displayWarning is supported)              |
| `action.text`            | `string` \| `{ code: string }` | Warning message text or constant reference                               |
| `action.blockEntry`      | `boolean`                      | If `true`, prevents data entry when the warning is displayed             |

#### Custom CSS

You can apply custom CSS styles to an entire dataset form using the `customCss` property. This allows for advanced styling and customization beyond the standard configuration options.

Example configuration:

```json
{
  "dataSets": {
    "DATASET_CODE": {
      "customCss": "input { min-width: 200px; }"
    }
  }
}
```

The CSS will be injected into the page and applied to all elements within the dataset form. You can target specific elements using standard CSS selectors.

**Note:** Be careful with custom CSS as it can affect the layout and usability of the form if not properly tested.


#### Texts Configuration

Texts in different parts of a section can be customized. Similar to data element texts, they can either be stored as strings or referenced from a constant that stores the string. `texts.totals` can be further customized to accept an array of strings, but only in cases where there are multiple total rows.


| Property    | Type                           | Description                                          |           |
| ----------- | ------------------------------ | ---------------------------------------------------- | --------- |
| `header`    | `string` \| `{ code: string }` | Text displayed above the section/dataset.            |           |
| `footer`    | `string` \| `{ code: string }` | Text displayed at the bottom of the section/dataset. |           |
| `rowTotals` | `string` \| `{ code: string }` | Label for row totals when displayed.                 | `"Total"` |
| `totals`    | `string` \| `{ code: string }` | Label for column totals.                             |           |
| `tabLabel`   | `string` \| `{ code: string }` | This label serves as the tab label and is taken from the first section within the tab (x.0 or x.1), determined by section order.                 |           |

```json
{
  "texts": {
    "header": {
      "code": "SECTION_HEADER"
    },
    "footer": "Footer text",
    "rowTotals": "Row totals",
    "totals": ["Column totals text 1", "Column totals text 2"]
  }
}
```

#### Sections Configuration

Each section is configured under the `sections` property using the section code as the key.

| Property              | Description                                                                                                  | Type                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------- |
| `calculateTotals`     | Configuration for automatic total calculations per section.                                                  | See [Calculate Totals config](#calculate-totals)         |
| `columnsDescriptions` | Descriptions for columns keyed by column identifier.                                                         | See [Column descriptions config](#column-descriptions)   |
| `disabled`            | When `true`, disables the entire section, preventing data entry in all fields.                               | `boolean`                                                |
| `disableComments`     | Overrides dataset-level comment setting for this section.                                                    | `boolean`                                                |
| `firstColumnConfig`   | Configuration for the first column appearance and behavior.                                                  | See [First Column Config](#first-column-config)          |
| `groupDescriptions`   | Descriptions for row groups keyed by group identifier.                                                       | See [Group descriptions config](#group-descriptions)     |
| `indicators`          | Indicator positioning and configuration within the section.                                                  | See [Indicators config](#indicators)                     |
| `indicatorsConfig`    | Advanced indicator configuration including positioning and custom headers.                                   | See [Indicators config](#indicators)                     |
| `periods`             | Configures period display for time-based views.                                                              | See [Period Configuration](#period)                      |
| `rows`                | Row configuration for grid-indicators-calculated view type.                                                  | See [Grid Rows config](#rows)                            |
| `rowsConfig`          | Row-specific configuration for grid-disaggregated-cocs and grid-category-columns view types.                                            | See [Rows Config](#rows-config)                          |
| `showIndex`           | Overrides dataset-level index display setting.                                                               | See [showIndex config](#show-index)                      |
| `sortRowsBy`          | Field name to sort rows by.                                                                                  | `string`                                                 |
| `styles`              | Custom styling for section elements (title, columns, rows, totals).                                          | See [Styles Configuration](#styles)                      |
| `subNationalDataset`  | ID of a dataset containing sub-national organization units. Used with `grid-with-subnational-ous` view type. | `string`                                                 |
| `tabs`                | Enables tabbed interface for sections. Order determines tab sequence.                                        | See [Tabs Configuration](#tabs)                          |
| `texts`               | Section-specific text customizations.                                                                        | See [Texts config](#texts-configuration)                 |
| `titleVariant`        | HTML heading level for section title.                                                                        | `"h1"` \| `"h2"` \| `"h3"` \| `"h4"` \| `"h5"` \| `"h6"` |
| `toggle`              | Conditional visibility based on data element values, external data, or organization units.                   | See [Toggle Configuration](#toggle-configuration)        |
| `toggleMultiple`      | Multiple condition toggle with AND/OR logic.                                                                 | See [Toggle Multiple config](#toggle-multiple)           |
| `totals`              | Defines total calculations with formulas and rules.                                                          | See [Totals Configuration](#totals-configuration)        |
| `viewType`            | Overrides dataset-level view type for this section.                                                          | See [View Types config](#view-types)                     |
| `virtualColumns`      | Dynamically generated columns from data elements or calculations.                                            | See [Virtual Columns config](#virtual-columns)           |
| `virtualRows`         | Dynamically generated rows using constants and data elements.                                                | See [Virtual Rows config](#virtual-rows)                 |

##### Calculate Totals

| Property      | Description                                                   | Type      |
| ------------- | ------------------------------------------------------------- | --------- |
| `totalDeCode` | Data element code where the calculated total should be stored | `string`  |
| `disabled`    | If `true`, disables the field so no info can be entered manually   | `boolean` |

Example config:

```json
{
  "calculateTotals": {
    "DE_MALES": {
      "totalDeCode": "DE_TOTAL_MALES",
      "disabled": false
    },
    "DE_FEMALES": {
      "totalDeCode": "DE_TOTAL_FEMALES",
      "disabled": false
    },
    "DE_NO_TOTAL": {
      "disabled": true
    }
  }
}
```

##### Column Descriptions

Section columns can be further customized to have a description:

```json
{
  "columnsDescriptions": {
    "Combined": "<%= DATA_ELEMENT_COMBINED %> Only data that cannot be disaggregated into separate health sectors",
    "Community": "Only data from the community health workers",
    "Private": "Only data from the private health facilities",
    "Public": {
      "code": "PUBLIC"
    }
  }
}
```

where `Combined`, `Community`, `Private`, `Public` are the column names from the table and `{code: "PUBLIC"}` is referencing a constant code that is used to store the description.

The column descriptions can also be controlled by a data element. As seen above, `DATA_ELEMENT_COMBINED` is the code of the data element used to change the value of the column description for the Combined column.

##### Group Descriptions

Section columns can be further customized to have a description:

```json
{
  "columnsDescriptions": {
    "Combined": "<%= DATA_ELEMENT_COMBINED %> Only data that cannot be disaggregated into separate health sectors",
    "Community": "Only data from the community health workers",
    "Private": "Only data from the private health facilities",
    "Public": {
      "code": "PUBLIC"
    }
  }
}
```

where `Combined`, `Community`, `Private`, `Public` are the column names from the table and `{code: "PUBLIC"}` is referencing a constant code that is used to store the description.

The column descriptions can also be controlled by a data element. As seen above, `DATA_ELEMENT_COMBINED` is the code of the data element used to change the value of the column description for the Combined column.

##### First Column Config

The first column of grid-based views can be customized with width and header text. This is useful for tables, grids, and grid-with-totals view types.

| Property | Type                           | Description                                          |
| -------- | ------------------------------ | ---------------------------------------------------- |
| `width`  | `number`                       | Width of the first column in pixels                  |
| `header` | `string` \| `{ code: string }` | Custom header text or constant reference for column  |

Example configuration:

```json
{
  "SECTION_CODE": {
    "viewType": "grid",
    "firstColumnConfig": {
      "width": 250,
      "header": { "code": "FIRST_COLUMN_HEADER_CONSTANT" }
    }
  }
}
```

##### Rows Config

For `grid-disaggregated-cocs` and `grid-category-columns` view types, rows can be individually configured to control visibility, custom naming, and hide specific rows.

| Property          | Type      | Description                                                     |
| ----------------- | --------- | --------------------------------------------------------------- |
| `cellsVisible`    | `boolean` | Controls whether cells in this row are visible                  |
| `rowNameConstant` | `string`  | Constant code to use for the row name                           |
| `hide`            | `boolean` | When `true`, completely hides this row from the form            |

Example configuration:

```json
{
  "SECTION_CODE": {
    "viewType": "grid-disaggregated-cocs",
    "rowsConfig": {
      "ROW_KEY_1": {
        "cellsVisible": true,
        "rowNameConstant": "ROW_NAME_CONSTANT_CODE"
      },
      "ROW_KEY_2": {
        "hide": true
      }
    }
  }
}
```

##### Indicators

Support for indicators works for viewType: `table`, `grid`, `grid-with-periods` and `grid-with-cat-option-combos`. By default indicators will be rendered at the end of each section.

Indicators must be added in a dataSet:

![image](https://github.com/EyeSeeTea/d2-autogen-forms/assets/461124/18862798-4bb6-43c3-8a3d-5b436dd82a0e)

and then in the section we want them to show up:

![image](https://github.com/EyeSeeTea/d2-autogen-forms/assets/461124/57f9f667-6f59-4bd3-9bfa-b6617b306f0a)

For viewTypes: `table` and `grid-with-periods` we can modify the position of an indicator referencing it by its code:

```json
{
  "SECTION_CODE": {
    "indicators": {
      "MY_INDICATOR_CODE": {
        "position": {
          // showing indicator MY_INDICATOR_CODE after dataElement MY_DATA_ELEMENT_CODE
          "dataElement": "MY_DATA_ELEMENT_CODE",
          "direction": "after" // before is the other valid value
        }
      }
    }
  }
}
```

You can add custom headers to `before` or `after` indicators using `indicatorsConfig`:

```json
{
  "SECTION_CODE": {
    "indicatorsConfig": {
      "position": "end",
      "before": {
        "headers": ["Custom Header Text", { "code": "CONSTANT_CODE" }]
      },
      "after": {
        "headers": ["right column title"]
      }
    }
  }
}
```

| Property             | Type                                                       | Description                                                      |
| -------------------- | ---------------------------------------------------------- | ---------------------------------------------------------------- |
| `position`           | `"start"` \| `"end"`                                      | Where to render indicators (start or end of section)             |
| `before.headers`     | `Array<string \| { code: string }>`                        | Headers to display before the indicators section                 |
| `after.headers`      | `Array<string \| { code: string }>`                        | Headers to display after the indicators section                  |

##### Period

**Relative Interval (multiple periods):**

```json
{
  "type": "relative-interval",
  "startOffset": -2,
  "endOffset": 0
}
```

**Section Offset (single period):**

```json
{
  "type": "section-offset",
  "offset": -1
}
```

| Property      | Type                                        | Description                                                  |
| ------------- | ------------------------------------------- | ------------------------------------------------------------ |
| `type`        | `"relative-interval"` \| `"section-offset"` | Period calculation method                                    |
| `startOffset` | `number`                                    | Starting year offset from dataset period (negative for past) |
| `endOffset`   | `number`                                    | Ending year offset from dataset period                       |
| `offset`      | `number`                                    | Single year offset from dataset period                       |

##### Rows

This property is used with `grid-indicators-calculated` view type:

| Property                      | Type       | Description                                           |
| ----------------------------- | ---------- | ----------------------------------------------------- |
| `code`                        | `string`   | Row identifier code                                   |
| `denominator.dataElementCode` | `string`   | Data element code for denominator value               |
| `value.dataElementCodes`      | `string[]` | Array of data element codes used in value calculation |
| `value.formula.value`         | `string`   | Formula expression for calculating the row value      |

```json
{
  "rows": [
    {
      "code": "ROW_COVERAGE",
      "denominator": {
        "dataElementCode": "DE_TARGET_POPULATION"
      },
      "value": {
        "dataElementCodes": ["DE_VACCINATED"],
        "formula": {
          "value": "(#{DE_VACCINATED} / #{DE_TARGET_POPULATION}) * 100"
        }
      }
    }
  ]
}
```

##### Show index

The `showIndex` config controls whether indices are displayed in the autogenerated forms. When enabled, it adds numerical prefixes to section and data element names following a hierarchical numbering scheme.

The `showIndex` configuration can be set at two levels in the data store configuration:

1. Dataset Level
2. Section Level

```json
{
  "dataSets": {
    "DATASET_CODE": {
      "showIndex": true,
      "sections": {
        "SECTION_CODE_1": {
          "showIndex": false
        },
        "SECTION_CODE_2": {
          "tabs": {
            "active": true,
            "order": "1.2"
          }
        }
      }
    }
  }
}
```

In this example:

- All sections in `DATASET_CODE` will show indices by default
- `SECTION_CODE_1` explicitly disables indices
- `SECTION_CODE_2` will display as "2.2 - Section Name" when rendered

##### Styles

A section has three distinct containers: title, columns and rows. The `styles` config gives us the option to add a background color to each container

```json
{
  "styles": {
    "columns": {
      "backgroundColor": "#cd853f"
    },
    "rows": {
      "backgroundColor": "#F7F7F7"
    },
    "title": {
      "backgroundColor": "#FFC0CB"
    },
    "totals": {
      "backgroundColor": "#01bff080"
    }
  }
}
```

| Property  | Type                                           | Description                    |
| --------- | ---------------------------------------------- | ------------------------------ |
| `title`   | `{ backgroundColor?: string, color?: string }` | Styling for section title      |
| `columns` | `{ backgroundColor?: string, color?: string }` | Styling for column headers     |
| `rows`    | `{ backgroundColor?: string, color?: string }` | Styling for data rows          |
| `totals`  | `{ backgroundColor?: string, color?: string }` | Styling for total rows/columns |

##### Tabs

Sections can be arranged in tabs. For example:

```json
{
  "tabs": {
    "active": true,
    "order": 0.1
  }
}
```

The sections will be arranged as tabs according to the `order` property which must always be a float.

- All sections with the same "tab" number before the decimal will be in the same tab.
- The sections in each tab will be arranged according to the order number after the decimal in an ascending order.
- `tabs.order` can support string or number types. String types are most preferred when the section order number is greater than 9 e.g. 0.10, 1.11, 2.21.

##### Tab Navigation

> _Available since v1.4.0_

When a dataset has tabbed sections, you can enable a bottom navigation bar that allows users to move sequentially between tabs using Previous/Next buttons and see their current position (e.g. "3/7").

This is configured at the **dataset level** (not section level):

```json
{
  "dataSets": {
    "DATASET_CODE": {
      "showNavigation": true
    }
  }
}
```

| Property         | Type      | Description                                                                 |
| ---------------- | --------- | --------------------------------------------------------------------------- |
| `showNavigation` | `boolean` | When `true`, displays a navigation bar below the active tab panel content.  |

**Behavior:**

- The navigation bar shows three elements: a **Previous** button (left), a **position indicator** X/Y (center), and a **Next** button (right).
- **Previous** is disabled on the first visible tab; **Next** is disabled on the last visible tab.
- The position indicator counts only **visible** tabs — tabs hidden by visibility rules (`tabs.rules.visible`, toggles, etc.) are excluded from both the position and total count.
- The "Others" tab (sections without `tabs.active: true`) is excluded from the navigation sequence.
- If the active tab becomes hidden (e.g. due to a visibility rule change), the navigation automatically switches to the first visible tab.

##### Toggle Configuration

This config controls section visibility based on conditions. We have these toggle types:

- Data element toggle
- Data element external toggle
- Org unit toggle

| Property       | Type                                                      | Description                                                 |
| -------------- | --------------------------------------------------------- | ----------------------------------------------------------- |
| `type`         | `"dataElement"` \| `"dataElementExternal"` \| `"orgUnit"` | Type of toggle condition                                    |
| `code`         | `string`                                                  | Data element code (for dataElement types)                   |
| `condition`    | `string`                                                  | JavaScript expression to evaluate (for dataElementExternal) |
| `orgUnits`     | `string[]`                                                | Organization unit IDs (for orgUnit type)                    |
| `dataElements` | `string[]`                                                | Data element codes affected (for orgUnit type)              |
| `condition`    | `"show"` \| `"hide"`                                      | Show or hide behavior (for orgUnit type)                    |
| `disabled`     | `boolean`                                                 | Whether the toggle is disabled                              |

**Data Element Toggle:**

```json
{
  "type": "dataElement",
  "code": "DE_ENABLE_SECTION",
  "disabled": false
}
```

**External Data Element Toggle:**

```json
{
  "type": "dataElementExternal",
  "code": "DE_EXTERNAL",
  "condition": "#{DE_EXTERNAL} === 'active'",
  "disabled": false
}
```

**Organization Unit Toggle:**

```json
{
  "type": "orgUnit",
  "orgUnits": ["OU_DISTRICT_A", "OU_DISTRICT_B"],
  "dataElements": ["DE_REGIONAL_DATA"],
  "condition": "show",
  "disabled": false
}
```

An example of the config is as follows

```json
{
  "toggle": {
    "type": "dataElement",
    "code": "DATA_ELEMENT_CODE",
    "condition": "false",
    "disabled": "true"
  }
}
```

This means the section would only be visible when the value of DATA_ELEMENT_CODE is equal to `false`.Additionally, the optional `disabled` property can be provided. This will disable the section as opposed to hiding it.

##### Toggle Multiple

Section contents can be optionally shown/hidden using multiple data elements as toggle. In the section configuration:

| Property          | Type                                                | Description                        |
| ----------------- | --------------------------------------------------- | ---------------------------------- |
| `logicalOperator` | `"AND"` \| `"OR"`                                   | How to combine multiple conditions |
| `conditions`      | `Array<{ dataElement: string, condition: string }>` | Array of conditions to evaluate    |

For example:

```json
{
  "toggleMultiple": {
    "logicalOperator": "AND",
    "conditions": [
      {
        "dataElement": "DE_TYPE",
        "condition": "#{DE_TYPE} === 'routine'"
      },
      {
        "dataElement": "DE_STATUS",
        "condition": "#{DE_STATUS} === 'active'"
      }
    ]
  }
}
```

This means the section would only be visible when the value of `DATA_ELEMENT_CODE_1` is equal to `true` AND `DATA_ELEMENT_CODE_2` equal to `false`

##### Totals Configuration

| Property            | Type                               | Description                                                        |
| ------------------- | ---------------------------------- | ------------------------------------------------------------------ |
| `dataElementsCodes` | `string[]`                         | Array of data element codes used in calculations                   |
| `formula`           | `string`                           | JavaScript expression for calculation using `#{CODE}` placeholders |
| `formulas`          | `Record<string, FormulaConfig>`    | Multiple named formulas with individual rules                      |
| `rules`             | `RuleConfig`                       | Conditional visibility/disabled rules for the total                |
| `strict`            | `boolean`                          | When `true`, empty data values are not converted to 0 in formulas. Defaults to `false`. |
| `texts`             | `{ name?: string, code?: string }` | Display labels for the total                                       |

- For horizontal totals we need to activate the checkbox **Show row totals** in the edit section modal in Maintenance -> Dataset -> Manage Section. Then in the json config we can include a `rowTotals` attribute to the `texts` section to control the name of the column.

```json
{
  "texts": {
    "rowTotals": "Total"
  }
}
```

or we can use a constant code:

```json
{
  "texts": {
    "rowTotals": {
      "code": "CODE_CONSTANT"
    }
  }
}
```

- For vertical columns we have the `totals` attribute. We need the code of the `dataElements` we want to interact and a formula where we can specify what kind of calculation we want to do.

```json
{
  "totals": {
    "dataElementsCodes": ["DATA_ELEMENT_1", "DATA_ELEMENT_2"],
    "formula": "<%= DATA_ELEMENT_1+DATA_ELEMENT_2 %>"
  }
}
```

The formula above sums the data values in `DATA_ELEMENT_1` and `DATA_ELEMENT_2`.

**Strict Mode for Totals:**

By default, empty data values are converted to 0 when calculating totals. You can change this behavior by setting `strict` to `true`:

```json
{
  "totals": {
    "dataElementsCodes": ["DATA_ELEMENT_1", "DATA_ELEMENT_2"],
    "formula": "<%= DATA_ELEMENT_1 + DATA_ELEMENT_2 %>",
    "strict": true
  }
}
```

When `strict` is `true`, if either `DATA_ELEMENT_1` or `DATA_ELEMENT_2` is empty, the total calculation will not automatically treat it as 0. This is useful when you want to distinguish between a value of 0 and a missing value.

We might also need to add a different formula for each column, for this we can use the `formulas` object that allows a reference to each column by its name:

```json
{
  "totals": {
    "dataElementCodes": [
      "DATA_ELEMENT_COMM",
      "DATA_ELEMENT_COMM_TOTAL",
      "DATA_ELEMENT_PRIV",
      "DATA_ELEMENT_PRIV_TOTAL",
      "DATA_ELEMENT_PUB",
      "DATA_ELEMENT_PUB_TOTAL"
    ],
    "formulas": {
      "Community based": {
        "formula": "<%= Math.round((DATA_ELEMENT_COMM/DATA_ELEMENT_COMM_TOTAL)*100) %>",
        "rules": {
          "condition": {
            "visible": {
              "dataElements": ["DATA_ELEMENT_CODE_3"],
              "condition": "< 80",
              "type": "dataElements"
            }
          }
        }
      },
      "Private Sector": {
        "formula": "<%= Math.round((DATA_ELEMENT_PRIV/DATA_ELEMENT_PRIV_TOTAL)*100) %>"
      },
      "Public Sector": {
        "formula": "<%= Math.round((DATA_ELEMENT_PUB/DATA_ELEMENT_PUB_TOTAL )*100) %>"
      }
    }
  }
}
```

The `rules` config can similarly be applied to totals as shown above.

Multiple total rows can also be configured in sections with `grid`, `grid-with-cat-option-combo` and `grid-with-periods` view types. The config to support multiple total rows is as follows:

```json
{
  "texts": {
    "totals": ["TOTALS_TEXT_1", "TOTALS_TEXT_2"]
  },
  "totals": {
    "TOTALS_TEXT_1": {
      "dataElementsCodes": ["DATA_ELEMENT_1", "DATA_ELEMENT_2"],
      "formula": "<%= DATA_ELEMENT_1+DATA_ELEMENT_2 %>"
    },
    "TOTALS_TEXT_2": {
      "dataElementsCodes": [
        "DATA_ELEMENT_1",
        "DATA_ELEMENT_2",
        "DATA_ELEMENT_3"
      ],
      "formula": "<%= DATA_ELEMENT_1+DATA_ELEMENT_2-DATA_ELEMENT_3 %>"
    }
  }
}
```

As seen above, when there are multiple total rows, there must also be multiple corresponding total texts.

Rules can also be applied to sections using the `totals` config:

```
"totals": {
  "dataElementCodes": ["DATA_ELEMENT_1", "DATA_ELEMENT_2"],
  "formulas": {
    "COLUMN_NAME": {
      "formula": "<%= Math.round((DATA_ELEMENT_1/DATA_ELEMENT_2)*100) %>",
      "type": "sections",
      "rules": {
          "condition": "< 5",
          "sectionCodes": ["SECTION_TO_HIDE"]
      }
    },
  }
}
```

where SECTION_TO_HIDE is only visible when the result of the totals formula is less than 5.

##### Virtual Columns

| Property                   | Type                              | Description                                     |
| -------------------------- | --------------------------------- | ----------------------------------------------- |
| `type`                     | `"dataElement"` \| `"calculated"` | Type of virtual column                          |
| `dataElementCode`          | `string`                          | Code for the virtual column data element        |
| `dataElementRefValue`      | `string`                          | Source data element code (for dataElement type) |
| `position`                 | `number`                          | Column position (0-based index)                 |
| `texts.columnNameCode`     | `string`                          | Constant code for column header text            |
| `formula.value`            | `string`                          | Calculation formula (for calculated type)       |
| `formula.dataElementCodes` | `string[]`                        | Data elements used in formula                   |

We can have the following types of virtual columns:
**Data Element Virtual Column:**

```json
{
  "type": "dataElement",
  "dataElementCode": "DE_VIRTUAL_COL",
  "dataElementRefValue": "DE_SOURCE",
  "position": 3,
  "texts": {
    "columnNameCode": "CONST_COL_NAME"
  }
}
```

**Calculated Virtual Column:**

```json
{
  "type": "calculated",
  "dataElementCode": "DE_CALC_COL",
  "position": 5,
  "texts": {
    "columnNameCode": "CONST_PERCENTAGE"
  },
  "formula": {
    "value": "(#{DE_NUM} / #{DE_DENOM}) * 100",
    "dataElementCodes": ["DE_NUM", "DE_DENOM"]
  }
}
```

##### Virtual Rows

| Property          | Type     | Description                      |
| ----------------- | -------- | -------------------------------- |
| `rowConstantCode` | `string` | Constant code for row label      |
| `dataElementCode` | `string` | Data element code for row values |

Example config:

```json
{
  "virtualRows": [
    {
      "rowConstantCode": "CONST_ROW_TOTAL",
      "dataElementCode": "DE_ROW_TOTAL"
    }
  ]
}
```

## Installation

Install and build the app by running:

```console
$ yarn install # first time only
$ yarn build
```

This will create a custom-data-form.html file in the dist folder at the root of the project. Subsequently, you can navigate to the dataset > design data entry form > paste the HTML content in the editor and then see your changes in the data entry.

On development, use:

```console
$ HOST=<address> PORT=<port> REACT_APP_DHIS2_BASE_URL=<dhis2_instance_url> REACT_APP_DHIS2_AUTH=<user:passwd> yarn start
```

For example:

```console
$ HOST=localhost PORT=8082 REACT_APP_DHIS2_BASE_URL=http://localhost:8080 REACT_APP_DHIS2_AUTH='admin:district' yarn start
```

To test on your local instance, the orgUnit, dataSet and period query parameters need to be set and the URL should be formatted as follows: http://localhost:8081?orgUnit=ID&dataSet=ID&period=PERIOD

## Basic configuration of the metadata

In the DHIS2 instance, navigate to:

- _Maintenance_ -> _Data set_ -> _Edit_: Add all the data elements that need to be displayed.
- _Maintenance_ -> _Data set_ -> _Manage sections_: Create a section for each table to display in the form.

## Autogen configurator app

Using the autogen configurator app, a user can create, update and delete custom forms for any data set (with a code) without having to access the data store directly.
![image](https://github.com/user-attachments/assets/8d7a1f6a-6c80-436b-a9f6-25b3585d716b)
