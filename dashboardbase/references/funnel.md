# Funnel widget

> **Load this file when:** building a funnel / conversion steps / pipeline stages / drop-off between steps.

## Purpose

Render an ordered set of stages (visits → signups → trials → paid) as bars sized against the first stage, with the conversion between neighbours as a pill — so the biggest drop-off reads at a glance. Stages run left to right on a wide card and stack as rows on a narrow one or a phone.

In a setup file, this widget's `type` is `funnel` (see `references/setup-files.md`).

## Resolved JSON schema

The `data` field of the response envelope must match this schema (all `$ref`s are inlined here, so this is the complete contract). A standalone copy is bundled at `assets/schemas/funnel.json` for use with a JSON Schema validator:

```json
{
  "required": [
    "stages"
  ],
  "type": "object",
  "properties": {
    "header": {
      "type": "object",
      "properties": {
        "title": {
          "type": "string",
          "nullable": true
        },
        "subtitle": {
          "type": "string",
          "nullable": true
        },
        "align": {
          "enum": [
            "Left",
            "Center",
            "Right"
          ],
          "type": "string",
          "nullable": true
        },
        "badge": {
          "required": [
            "text"
          ],
          "type": "object",
          "properties": {
            "text": {
              "minLength": 1,
              "type": "string"
            },
            "icon": {
              "enum": [
                "ArrowUp",
                "ArrowDown",
                "Star"
              ],
              "type": "string",
              "nullable": true
            },
            "color": {
              "enum": [
                "Success",
                "Warning",
                "Danger",
                "Blue",
                "Green",
                "Red",
                "Yellow",
                "Orange",
                "Light",
                "Dark",
                "Gray",
                "Gray1",
                "Gray3",
                "Gray4"
              ],
              "type": "string",
              "nullable": true
            },
            "fill": {
              "enum": [
                "Solid",
                "Clear",
                "Outline",
                "Dot"
              ],
              "type": "string",
              "nullable": true
            }
          },
          "additionalProperties": false,
          "nullable": true
        },
        "color": {
          "enum": [
            "Success",
            "Warning",
            "Danger",
            "Blue",
            "Green",
            "Red",
            "Yellow",
            "Orange",
            "Light",
            "Dark",
            "Gray",
            "Gray1",
            "Gray3",
            "Gray4"
          ],
          "type": "string",
          "nullable": true
        },
        "size": {
          "enum": [
            "S",
            "M",
            "L",
            "XL"
          ],
          "type": "string",
          "nullable": true
        },
        "unit": {
          "maxLength": 24,
          "type": "string",
          "nullable": true
        },
        "label": {
          "maxLength": 40,
          "type": "string",
          "nullable": true
        }
      },
      "additionalProperties": false,
      "nullable": true
    },
    "stages": {
      "maxItems": 8,
      "minItems": 2,
      "type": "array",
      "items": {
        "required": [
          "label",
          "value"
        ],
        "type": "object",
        "properties": {
          "label": {
            "maxLength": 40,
            "minLength": 1,
            "type": "string"
          },
          "value": {
            "type": "number",
            "format": "double"
          },
          "prefix": {
            "type": "string",
            "nullable": true
          },
          "postfix": {
            "type": "string",
            "nullable": true
          },
          "color": {
            "enum": [
              "Success",
              "Warning",
              "Danger",
              "Blue",
              "Green",
              "Red",
              "Yellow",
              "Orange",
              "Light",
              "Dark",
              "Gray",
              "Gray1",
              "Gray3",
              "Gray4"
            ],
            "type": "string",
            "nullable": true
          }
        },
        "additionalProperties": false
      },
      "x-placeholder": true
    },
    "headers": {
      "maxItems": 6,
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "title": {
            "type": "string",
            "nullable": true
          },
          "subtitle": {
            "type": "string",
            "nullable": true
          },
          "align": {
            "enum": [
              "Left",
              "Center",
              "Right"
            ],
            "type": "string",
            "nullable": true
          },
          "badge": {
            "required": [
              "text"
            ],
            "type": "object",
            "properties": {
              "text": {
                "minLength": 1,
                "type": "string"
              },
              "icon": {
                "enum": [
                  "ArrowUp",
                  "ArrowDown",
                  "Star"
                ],
                "type": "string",
                "nullable": true
              },
              "color": {
                "enum": [
                  "Success",
                  "Warning",
                  "Danger",
                  "Blue",
                  "Green",
                  "Red",
                  "Yellow",
                  "Orange",
                  "Light",
                  "Dark",
                  "Gray",
                  "Gray1",
                  "Gray3",
                  "Gray4"
                ],
                "type": "string",
                "nullable": true
              },
              "fill": {
                "enum": [
                  "Solid",
                  "Clear",
                  "Outline",
                  "Dot"
                ],
                "type": "string",
                "nullable": true
              }
            },
            "additionalProperties": false,
            "nullable": true
          },
          "color": {
            "enum": [
              "Success",
              "Warning",
              "Danger",
              "Blue",
              "Green",
              "Red",
              "Yellow",
              "Orange",
              "Light",
              "Dark",
              "Gray",
              "Gray1",
              "Gray3",
              "Gray4"
            ],
            "type": "string",
            "nullable": true
          },
          "size": {
            "enum": [
              "S",
              "M",
              "L",
              "XL"
            ],
            "type": "string",
            "nullable": true
          },
          "unit": {
            "maxLength": 24,
            "type": "string",
            "nullable": true
          },
          "label": {
            "maxLength": 40,
            "type": "string",
            "nullable": true
          }
        },
        "additionalProperties": false
      },
      "nullable": true
    },
    "conversion": {
      "enum": [
        "Previous",
        "First"
      ],
      "type": "string",
      "title": "Conversion from",
      "default": "Previous",
      "nullable": true
    },
    "ticksX": {
      "title": "Stage labels",
      "type": "boolean",
      "default": true,
      "nullable": true
    }
  },
  "additionalProperties": false
}
```

## Example response

```json
{
  "title": "Signup funnel",
  "actions": [
    {
      "title": "Open funnel",
      "type": "link",
      "url": "https://example.com/funnel"
    }
  ],
  "data": {
    "header": {
      "title": "0.85%",
      "subtitle": "Visitor to paid, last 30 days",
      "badge": {
        "text": "+0.1 pts",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "stages": [
      {
        "label": "Visitors",
        "value": 48200
      },
      {
        "label": "Signups",
        "value": 6120
      },
      {
        "label": "Trials",
        "value": 2310
      },
      {
        "label": "Paid",
        "value": 412
      }
    ]
  }
}
```

## Example request

```bash
curl -X GET 'https://api.dashboardbase.com/example/funnel'
```

## Header — headline, subtitle, and colored badge

The `header` block is **optional**, and this widget reads fine without one — several of the bundled examples omit it. Include it when there is a headline worth showing above the widget. Use the three parts together:

- `title` — the headline number or aggregate of the series (e.g. `"1,010"` total).
- `subtitle` — the plain-text context line. Best use: state the time window (`"Last 7 days"`), and when your endpoint handles `?dateRange=`, echo the selected range here so users can see the filter is applied.
- `badge` — the colored element: `{ "text": "+8%", "icon": "ArrowUp", "color": "Success" }`. Color and icon render **only** on the badge — a trend placed in `subtitle` shows as plain text.

```json
{
  "header": {
    "title": "1,010",
    "subtitle": "Last 7 days",
    "badge": { "text": "+8%", "icon": "ArrowUp", "color": "Success" }
  }
}
```

### More than one header — the header strip

`headers` takes an array of the same block, so one endpoint can carry several headline numbers
above the widget instead of needing a separate KPI widget for each. `header` is merged in **first**,
so `header` plus `headers` is one list: send only `header`, only `headers`, or both.

The strip lays its blocks out in **equal columns**, and `header` plus `headers` may total at most
**6** — one per pair of grid columns. A seventh is a validation error, not a silent truncation. On a
phone the strip wraps to two per row and the widget grows taller to fit, so a six-block strip stays
readable there too.

```json
{
  "header": { "title": "395", "subtitle": "Visitors", "badge": { "text": "+348.9%", "icon": "ArrowUp", "color": "Success" } },
  "headers": [
    { "title": "932", "subtitle": "New visitors", "badge": { "text": "+565.7%", "icon": "ArrowUp", "color": "Success" } },
    { "title": "1m 50s", "subtitle": "Avg. engagement" },
    { "title": "150K", "subtitle": "Total visitors" }
  ]
}
```

Every block in `headers` needs a `title` — an entry without one renders as an empty column, so it is
rejected.

## Multiple series

Send the stages in order, top of the funnel first, each with its real count — the widget works out every conversion itself, so never send percentages as values.

```json
{
  "header": { "title": "412", "subtitle": "Paid this month" },
  "stages": [
    { "label": "Visitors", "value": 48200 },
    { "label": "Signups", "value": 6120 },
    { "label": "Trials", "value": 2310 },
    { "label": "Paid", "value": 412 }
  ]
}
```

Each pill shows the conversion from the stage before (`Signups` = 12.7% of `Visitors`). Set `conversion: "First"` to measure every stage against the first instead — how much of the top survives to that step, the usual read for a sales pipeline. Put the overall conversion, or the count that matters, in `header.title`.

**Mark the stage to look at** with `color` on that stage — the step with the worst drop in `Warning` or `Danger`, the goal stage in `Success`. Stages without a colour use the card's own ink, so one coloured stage stands out.

**Units** go on each stage's `prefix`/`postfix` (`"$"`, `" deals"`), the same as a chart value.

**Hide the stage names** with `ticksX: false` when the title already says what the steps are — the readings and conversion chips stay, and hovering a stage still names it.



## Variations

Other shapes and styling for this widget — pick the one closest to your data:

### Checkout drop-off

A store's path from session to purchase, with the step that loses the most people coloured so it reads first.

```json
{
  "title": "Checkout funnel",
  "actions": [
    {
      "title": "Open analytics",
      "type": "link",
      "url": "https://example.com/checkout"
    }
  ],
  "data": {
    "header": {
      "title": "2.9%",
      "subtitle": "Session to purchase, this week",
      "badge": {
        "text": "-0.4 pts",
        "icon": "ArrowDown",
        "color": "Danger"
      }
    },
    "stages": [
      {
        "label": "Sessions",
        "value": 31400
      },
      {
        "label": "Product views",
        "value": 18900
      },
      {
        "label": "Added to cart",
        "value": 4720
      },
      {
        "label": "Checkout",
        "value": 1640,
        "color": "Warning"
      },
      {
        "label": "Purchased",
        "value": 912
      }
    ]
  }
}
```

### Sales pipeline against the top

Deals moving through pipeline stages, each stage read as a share of every lead that came in — `conversion: "First"`.

```json
{
  "title": "Pipeline",
  "actions": [
    {
      "title": "Open CRM",
      "type": "link",
      "url": "https://example.com/crm"
    }
  ],
  "data": {
    "header": {
      "title": "38 won",
      "subtitle": "This quarter",
      "badge": {
        "text": "+12%",
        "icon": "ArrowUp",
        "color": "Success"
      }
    },
    "stages": [
      {
        "label": "Leads",
        "value": 640
      },
      {
        "label": "Qualified",
        "value": 312
      },
      {
        "label": "Demo",
        "value": 154
      },
      {
        "label": "Proposal",
        "value": 71
      },
      {
        "label": "Won",
        "value": 38,
        "color": "Success"
      }
    ],
    "conversion": "First"
  }
}
```

### Hiring funnel

Applicants through to hires for an open role — a long funnel with a steep top, measured step to step.

```json
{
  "title": "Hiring · Senior engineer",
  "actions": [
    {
      "title": "Open ATS",
      "type": "link",
      "url": "https://example.com/ats"
    }
  ],
  "data": {
    "header": {
      "title": "3 hired",
      "subtitle": "Since the role opened"
    },
    "stages": [
      {
        "label": "Applied",
        "value": 486
      },
      {
        "label": "Screened",
        "value": 112
      },
      {
        "label": "Interviewed",
        "value": 34
      },
      {
        "label": "Offer",
        "value": 5
      },
      {
        "label": "Hired",
        "value": 3
      }
    ],
    "ticksX": false
  }
}
```

### Funnel on a coloured card

The funnel a board is built around, given the brand colour so it reads as the headline card.

```json
{
  "title": "Campaign funnel",
  "actions": [
    {
      "title": "Open campaign",
      "type": "link",
      "url": "https://example.com/campaign"
    }
  ],
  "data": {
    "header": {
      "title": "4.1%",
      "subtitle": "Click to signup"
    },
    "stages": [
      {
        "label": "Impressions",
        "value": 210000
      },
      {
        "label": "Clicks",
        "value": 9400
      },
      {
        "label": "Landing views",
        "value": 7100
      },
      {
        "label": "Signups",
        "value": 386
      }
    ]
  },
  "color": "Blue"
}
```

### More examples

To see one in full, add `?variant=<id>` to the example request above — it returns that example's complete response.

- `funnel-onboarding` — **Onboarding steps.** The steps a new account takes to get set up — which one people stall on, step by step.

## Validation

The contract enforces the constraints declared in the schema above (required fields, value ranges, enum values). If the response does not satisfy them, dashboardbase renders the widget in an error state. Before declaring done, validate the response. If the `validate_widget_response` tool is available, call it with the full response body — that checks against the live contract. Otherwise validate the response's `data` field against `assets/schemas/funnel.json` with any JSON Schema validator (e.g. `ajv`, python `jsonschema`).

## Styling

Styling fields use the enums documented in `SKILL.md`:

- `WidgetDataColor` — color of badges, datasets, values
- `WidgetDataAlign` — text alignment
- `WidgetDataSize` — text/icon size
- `WidgetDataIcon` — `ArrowUp` / `ArrowDown` for a change, `Star` for a rating
- `WidgetDataFill` — badge fill style

All values are case-sensitive (`"Success"`, not `"success"`).

## Common mistakes

- Sending percentages as stage values — send the real count per stage (`48200`, `6120`); the conversion pills are worked out from them.
- Sending the stages out of order — the first stage is the top of the funnel, and every pill is read against the stage before it.
- Using a Funnel for parts of a total — stages are steps one group passes through, each a subset of the one before. Categories that add up to a whole belong in a DonutChart or a stacked BarChart.
- Sending a single stage, or more than 8 — a funnel needs at least two steps to have a conversion, and past eight the labels no longer fit on a card.
- A later stage larger than the one before it — a funnel only narrows. If a step can be entered without the one before, it is not a funnel step; show it elsewhere.
- Sending more than 6 header blocks — `header` and `headers` together may hold at most 6, one per pair of grid columns. Everything past the sixth is a validation error, not a silent truncation.
