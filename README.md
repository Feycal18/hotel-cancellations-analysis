# Hotel booking cancellations: who cancels, and what can be done?

## Business question
Which bookings are cancelled most often, and how could a hotel reduce cancellations?

## Data
Hotel Booking Demand dataset (Antonio, de Almeida and Nunes, Data in Brief, 2019, CC BY 4.0), in the cleaned TidyTuesday version. Real anonymised bookings from a city hotel and a resort hotel in Portugal, July 2015 to August 2017.

Tools: Python, DuckDB (SQL), Google Colab.

## Key findings
- The cancellation rate rises with lead time. Above 180 days it reaches 64.1% (city) and 41.6% (resort).
- Bookings made more than 180 days ahead account for about one third of all cancellations.
- Among long lead time bookings without deposit, Online TA has the highest rate: 51.8% (city) and 56.6% (resort), about 4,000 cancelled bookings.

## Data warning
"Non Refund" bookings show cancellation rates close to 100%. The data does not explain why. This should be checked with the hotel team before drawing conclusions, so these bookings are not used for the recommendation.

## Recommendation (to be tested)
For Online TA bookings made more than 180 days ahead: ask for a deposit or card guarantee, with free cancellation until a set date (for example 30 days before arrival). Test on one hotel first and track both the cancellation rate and the booking volume, since stricter terms may reduce demand.

## Limits
- The analysis shows associations, not causes.
- Cancelled value is not necessarily lost revenue: rooms may be resold.
- The data is from 2015 to 2017.
