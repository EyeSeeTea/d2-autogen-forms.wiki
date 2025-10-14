# d2-autogen-forms. Data Entry custom forms on steroids.

## General information

d2-autogen-forms is a tool that generates custom forms for datasets. It is developed using [d2-autogen-forms](https://github.com/EyeSeeTea/d2-autogen-forms). The DHIS2 data entry app provides a default view for users to collect information for different datasets. However, users can add any custom form (in any valid HTML, CSS, and JS) and modify the default view. This allows users to tailor the data entry app to their specific needs.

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
    "CATEGORY_OPTION_CODE_1": { "visible" : false}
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

```json
{
  "categoryCombinations": {
    "CC_CODE1": {
      "viewType": "shortName"  // or "name" or "formName"
    }
  }
}
```
This config will display the category combination by the view type ("name", "formName", "shortName") across the data entry form.

### Category option customizations

```json
{
  "categoryOptions": {
    "CATEGORY_OPTION_CODE_1": { "visible" : false } // or true
  }
}
```
This config sets the visibility of a category option (i.e. `CATEGORY_OPTION_CODE_1`) across the form. 

### Section view types

#### View mode: Table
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

#### View mode: Grid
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

#### View mode: Grid with periods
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

#### View mode: Grid with totals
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
        Data element                                Category option combos
    - ITNs - Extended                         [Public, Private, Community, Combined]
    - ITNs - Total                            [default]
    - ITNs - Basic                            [default]
    - Policy - Extended                       [Public, Private, Community, Combined]
    - Policy - Total                          [default]
    - Policy - Basic                          [default]

This view type will then create this table:

                                           |                   Extended                      |
                        |      Basic       |  Public  |  Private  |  Combined  |  Community  |  Total
    ----------------------------------------------------------------------------------------------------
    ITNs                |                  |          |           |            |             |
    Policy              |                  |          |           |            |             |

#### View mode: Grid with combos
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
            
                

#### View mode: Grid with category option combos
```
  viewType: "grid-with-cat-option-combos"
```
This is the default data entry form, where the data elements and category option combinations.

An example for section ITNs:            
          Data element                                Category option combos
    - ITNs - Basic                            [Public, Private, Community, Combined]
    - ITNs - Extended - Written Policy        [Public, Private, Community, Combined]
    - ITNs - Extended - Policy Implemented    [Public, Private, Community, Combined]
    - ITNs - Extended - Policy Extra          [Public, Private, Community, Combined, default]

    This will create this table:

                                           |  Public  |  Private  |  Combined  |  Community  |  default
    ----------------------------------------------------------------------------------------------------
    ITNs - Basic                           |          |           |            |             |
                     | Written Policy      |          |           |            |             |
    ITNs - Extended  | Policy Implemented  |          |           |            |             |
                     | Policy Extra        |          |           |            |             |

#### View mode: Disaggregated category option combos grid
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

#### View mode: Grid with subnational OUs
```
  viewType: "grid-with-subnational-ous"
```

#### View mode: Matrix Grid
```
  viewType: "matrix-grid"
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

## Advanced customizations on datastore

### columnsDescriptions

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

### optionSet

It is possible to configure an `optionSet` for data elements so that a drop-down menu will be displayed instead of the classic input component in the autogenerated form. This is a useful option when a user has a TEXT data element but wishes to restrict the values that can be entered.

An illustration of this configured in the datastore would be:

```json
{
  "dataElements": {
    "DE_CODE1": {
      "selection": {
        "optionSet": {
          "code": "OPTION_CODE1"
        }
      }
    },
  }
}
```

Here, we are configuring the autogenerated form to display a multiselect dropdown field to the user with the code "DE_CODE1". The values for the drop-down field will be the values in the `optionSet` with the code "OPTION_CODE1".

### widget

The data element widget is also customizable.

```json
{
  "dataElements": {
    "DE_CODE1": {
      "selection": {
        "isMultiple": true,
        "widget": "dropdown", // or "radio" or "sourceType"
      }
    },
  }
}
```

### rules

We have two types of rules - data element rules and section rules. 

#### Data element rules
We can add `rules` to a specific data element to modify the state of other data elements:
```json
{
  "dataElements": {
    "DATA_ELEMENT_CODE": {
      "rules": {
        "disabled": {
          "dataElements": ["DATA_ELEMENT_CODE_1", "DATA_ELEMENT_CODE_2"],
          "condition": "false",
          "type": "dataElements",
        },
        "visible": {
          "dataElements": ["DATA_ELEMENT_CODE_3"],
          "condition": "true",
          "type": "dataElements",
        }
      }
    }
  }
}
```

A data element rule can have two types:
- `disabled`
- `visible`

In the config above, we have a `disabled` rule and a `visible` rule for a data element with code `DATA_ELEMENT_CODE`. The `rules` config above is basically doing this:
- When the value of the dataElement `DATA_ELEMENT_CODE` is equal to `false`, the data elements `DATA_ELEMENT_CODE_1` and `DATA_ELEMENT_CODE_2` will be disabled.
- When the value of `DATA_ELEMENT_CODE` is equal to false, the data element with code `DATA_ELEMENT_CODE` is hidden.


##### Rule config parameters

A data element rule has three params:
- data elements to be affected
- a condition that will be compared against the value of the current data element and
- the `dataElements` rule type

##### Total config rules

Similarly, we can apply data element rules to the totals config:
```
"totals": {
  "dataElementCodes": ["DATA_ELEMENT_1", "DATA_ELEMENT_2"],
  "formulas": {
    "COLUMN_NAME": {
      "formula": "<%= Math.round((DATA_ELEMENT_1/DATA_ELEMENT_2)*100) %>",
      "type": "dataElements",
      "rules": {
        "visible": {
          "condition": "< 5",
          "dataElements": ["DE_TO_HIDE"]
        }
      }
    },
  }
}
```
where DE_TO_HIDE is only visible when the result of the totals formula is less than 5. 

##### Rules with multiple conditions

We can also apply rules based on options for the data element values:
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


#### Section rules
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


Rule conditions can be boolean values wrapped in a string or calculations *(as shown above)*, for example: "< 80", "!== 20". This is the list of supported operators:
- Less than: <
- Greater than: >
- Less than or equal to: <=
- Greater than or equal to: >=
- Not equal: !=, !==
- Equal: ==, === 

### showIndex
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

### styles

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

### tabs

Sections can be customized as tabs.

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

### texts

Texts in different parts of the section can be customized. They can either be stored as strings or referenced from a constant that stores the string. `texts.totals` can be further customized to accept an array of strings, but only in cases where there are multiple total rows.


```json
{
  "texts": {
    "header": {
      "code": "SECTION_HEADER"
    },
    "footer": "Footer text",
    "name": "Section name text",
    "rowTotals": "Row totals",
    "totals": ["Column totals text 1", "Column totals text 2"]
  }
}
```

### titleVariant

This section property customizes the style of the section name:

```json
{
  "titleVariant": "h1" | "h2" | "h3" | "h4" | "h5" | "h6"
}
```

### toggle

Section contents can be optionally shown/hidden using a dataElement as toggle. In the section configuration:

```json
{
  "toggle": {
    "type": "dataElement",
    "code": "DATA_ELEMENT_CODE",
    "condition": "false"
  }
}
```
This means the section would only be visible when the value of DATA_ELEMENT_CODE is equal to `false`.

Additionally, an optional `disabled` property can be provided. This will disable the section as opposed to hiding it. 
```json
{
  "toggle": {
    "code": "DE_CODE",
    "type": "dataElement",
    "disabled": "true"
  }
}
```

### toggleMultiple

Section contents can be optionally shown/hidden using multiple data elements as toggle. In the section configuration:

```json
{
  "toggleMultiple": [
    {
      "dataElement": "DATA_ELEMENT_CODE_1",
      "condition": "true"
    },
    {
      "dataElement": "DATA_ELEMENT_CODE_2",
      "condition": "false"
    }
  ]
}
```

This means the section would only be visible when the value of DATA_ELEMENT_CODE_1 is equal to `true` AND DATA_ELEMENT_CODE_2 equal to `false`

### totals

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
    "totals": [
      "TOTALS_TEXT_1",
      "TOTALS_TEXT_2"
    ]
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

### indicators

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
