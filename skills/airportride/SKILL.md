---
name: airportride
description: Plan rides to the airport with AirportRide's tools (plan departure time, size vehicle, estimate typical fare, compare fare quotes, draft ride request, ride reminders). Use when someone asks for help with any of these.
---

# AirportRide

The plugin connects the `airportride` MCP server. Pick the tool that matches the question:

- **Plan departure time** (`plan_departure_time`): Work out when to be picked up for a flight: traffic-adjusted drive plus typical check-in, bag-drop, security and walking buffers for the airport's size, with a step-by-step breakdown.
- **Size vehicle** (`size_vehicle`): Pick the smallest vehicle class (sedan, SUV, minivan, large SUV, passenger van, sprinter van) that fits a party's seats and luggage, using typical capacities, or how many vans are needed.
- **Estimate typical fare** (`estimate_typical_fare`): Estimate a typical US price range for an airport ride by type (rideshare standard or XL, black car sedan or SUV, taxi, shared shuttle) from distance and drive time, with tip range and per-person cost, using built-in reference rates.
- **Compare fare quotes** (`compare_fare_quotes`): Rank 2-8 airport ride quotes you already have by all-in cost (fare + fees + tip if not included) plus flight tracking, free wait time and free cancellation (score = 60% price, 20% tracking, 10% wait, 10% cancellation).
- **Draft ride request** (`draft_ride_request`): Draft (never send) a scheduled airport-ride request message with date, pickup time, airport, riders, bags, vehicle and flight number, asking for a fixed all-in fare, flight tracking and cancellation terms, plus a confirm checklist.
- **Ride reminders** (`ride_reminders`): Compute reminder times for an airport pickup: confirm the booking 24 h before, check flight and traffic 3 h before, bags ready 1 h before, curb 10 min before, plus online check-in opening and custom leads.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
