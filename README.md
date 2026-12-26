# TinkerHub Feedback

Collecting feedback after events helps us understand the participant experience and improve future events.

This site redirects participants to a reusable Fillout feedback form, passing the respective event ID as a URL parameter.

## Feedback Form

**Form URL:**
https://forms.fillout.com/t/mDYbnPiqVyus?event_id=xxxxx

Replace `xxxxx` with the unique event ID.

## NPS Score

The Net Promoter Score (NPS) measures how likely participants are to recommend an event to others.

Participants are categorised into three groups:

- **Promoters (9–10):** Likely to recommend the event.
- **Passives (7–8):** Neutral about the experience.
- **Detractors (1–6):** Unlikely to recommend the event.

NPS is calculated using the following formula:

\[
NPS=\frac{\text{Promoters}-\text{Detractors}}{\text{Total responses}}\times100
\]

The score ranges from −100 to +100.

For more information, see [Net Promoter Score](https://en.wikipedia.org/wiki/Net_promoter_score).

## Calculating NPS

**Feedback spreadsheet:** [Google Sheets](https://docs.google.com/spreadsheets/d/1u5wiouuenbdna6_uyy0e_neyk3sj2cjxb1z1q_-_-ra/edit?usp=sharing)

The spreadsheet has two sheets: 

- **feedback:** Contains feedback generated from fillout 
- **nps:** Contains NPS score of events. If an event is not present, please add it using the NPS formula. 

To calculate the NPS for a particular event, replace `"event_id"` in the following formula with the corresponding event ID and paste it into an empty cell.

```excel
=LET(
  event_id, "event_id",
  promoters, COUNTIFS(feedback!H:H,event_id,feedback!C:C,">=9",feedback!C:C,"<=10"),
  detractors, COUNTIFS(feedback!H:H,event_id,feedback!C:C,">=1",feedback!C:C,"<=6"),
  total, COUNTIFS(feedback!H:H,event_id,feedback!C:C,">=1",feedback!C:C,"<=10"),
  IF(total=0,"No responses",100*(promoters-detractors)/total)
)
```

The formula automatically filters responses by event ID and calculates the corresponding NPS. If no valid responses exist, it displays “No responses”.
