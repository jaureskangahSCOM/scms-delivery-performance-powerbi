# SCMS Delivery Performance: Power BI dashboard

A five-page Power BI report on nine years of HIV medicine and test kit deliveries. It answers three questions: do health commodities arrive on time, what does it cost to move them, and where should managers act first?

The data covers **10,324 delivery lines** worth **$1.63 billion**, delivered to **43 countries** between May 2006 and September 2015.

## Key findings

- **Most deliveries are on time.** 88.5% of lines arrived on or before the scheduled date.
- **Lateness is concentrated in warehouse shipments.** 17.2% of lines shipped from regional distribution centers (RDC) were late, against 5.3% of lines shipped directly by vendors. In 2014 the gap was 37.4% against 2.0%.
- **Late lines carry more value.** They are 11.5% of lines but 15.9% of value ($259M).
- **Central Africa is the least reliable region**, with 22.1% of lines late.
- **Air freight costs about four times as much as road:** $6.53 per kg against $1.59 by truck.
- **Drug prices fell, but test kit prices did not.** Efavirenz 600mg dropped from $15.47 to $3.21 per pack between 2007 and 2015, while Determine HIV test kits rose from $78 to $86.

## Report pages

| Page | Question it answers |
|---|---|
| Executive Overview | Are we delivering on time, and at what scale? |
| Delivery Reliability | Where, when and how badly are deliveries late? |
| Freight and Shipping Cost | What drives freight cost? |
| Vendors and Prices | Which vendors matter, and are prices falling? |
| Country Performance | Which countries need attention first? |

Each page opens with a headline sentence written by a DAX measure, so it updates when you change a filter.

<img width="916" height="518" alt="Executive Overview" src="https://github.com/user-attachments/assets/5008d093-7869-4531-adf6-8de2f970de77" />

<img width="917" height="524" alt="Delivery Reliabilty" src="https://github.com/user-attachments/assets/09a5e174-0bbd-4d46-9111-76aac710613c" />

<img width="916" height="521" alt="Freight and Shipping Cost" src="https://github.com/user-attachments/assets/2c01a6ea-e7da-4c15-94fb-b3d574ee3ed0" />

<img width="919" height="523" alt="Vendors and Prices" src="https://github.com/user-attachments/assets/854250bf-f031-47b6-b8d1-f84ca34221c0" />

<img width="917" height="523" alt="Country Performance" src="https://github.com/user-attachments/assets/b7f461ce-ab7f-4d5a-877e-8a7ba96895be" />

## Open the report

You need Windows and a recent version of Power BI Desktop.

1. Clone or download this repository.
2. Open `SCMS_Delivery_Project.pbip`.
3. Go to **Home > Transform data > Edit parameters** and set `SourceFilePath` to the full path of `SCMS_Delivery_History_Dataset.csv` on your computer.
4. Click **Home > Refresh**. The report is empty until you do this, because the data cache is not stored in the repository.

## Data model

A star schema, built from the single CSV file with Power Query:

| Table | Content |
|---|---|
| `Deliveries` | One row per delivery line: value, quantity, freight, weight, days late |
| `Date` | Calendar, linked to the delivery date |
| `Country` | Country and region |
| `Vendor` | Vendor names and a direct vendor flag |
| `Product` | Item, product group, molecule, brand and dosage form |
| `_Measures` | 47 DAX measures: 28 for analysis and 19 hidden ones for headlines, captions and colors |

## How the figures are calculated

- **Late** means delivered after the scheduled date. Early deliveries count as on time.
- **Years** are delivery years. Data for 2015 stops on 14 September, so year-over-year figures compare the same period in both years.
- **Freight share of value** (4.5%) only uses lines whose shipment has a recorded freight cost, which is 93% of delivered value. Many lines record their freight on another line of the same shipment, and the calculation accounts for this.
- **Freight cost per kg** leaves out nine lines with implausible weights.
- **Vendor rankings** exclude "SCMS from RDC", which is the program's own warehouse stock.
- **Regions** were added for this report. They are not in the source data.
- **Targets** are not in the source data either, so KPIs compare with the previous year.

## Repository structure

```text
SCMS_Delivery_Project.pbip             Open this file in Power BI Desktop
SCMS_Delivery_Project.Report/          Pages, visuals and theme (PBIR)
SCMS_Delivery_Project.SemanticModel/   Tables, relationships and measures (TMDL)
SCMS_Delivery_History_Dataset.csv      Source data
_brief/report-spec.md                  Design and measure specification
```

## Data source

The SCMS Delivery History dataset covers shipments made by the Supply Chain Management System (SCMS), a program funded by the United States government through PEPFAR and administered by USAID.
<img width="916" height="518" alt="Executive Overview" src="https://github.com/user-attachments/assets/60735722-5ddc-43d8-a15a-1ff670ac1601" />
