# Travel Agent (Custom Tools)

A travel agent that helps users plan trips by searching for flights, searching for hotels, and calculating budgets.

## Running the Agent

```bash
adk web
```

---

## Testing & Example Prompts

### Test 1: Flight search

**Prompt:**
> I want to fly to Paris on 2025-12-15

**Expected behavior:**
- Agent calls `search_flights(destination="Paris", departure_date="2025-12-15")`
- Tool returns 2 flight options
- Agent presents options with flight numbers, prices, and durations

**What to notice:**
- Agent automatically extracted destination and date from natural language
- Tool returned structured data with multiple flight options
- Agent formatted results naturally for the user

---

### Test 2: Complete trip planning

**Prompt:**
> Plan a 3-night trip to Tokyo starting 2025-12-20

**Expected behavior:**
1. Agent calls `search_flights(destination="Tokyo", departure_date="2025-12-20")`
2. Agent calls `search_hotels(city="Tokyo", check_in_date="2025-12-20")`
3. Agent picks reasonable flight and hotel from options
4. Agent calls `calculate_trip_budget(flight_price, hotel_price, 3)`
5. Agent presents complete trip plan with total cost breakdown

**What to notice:**
- Agent orchestrated 3 different tool calls
- Tools worked together sequentially
- Final response synthesizes all information
- Natural language presentation of structured data

---

### Test 3: Error handling

**Prompt:**
> Find hotels in London

**Expected behavior:**
- Agent calls `search_hotels(city="London", check_in_date=...)`
- Tool returns error: `{"status": "error", "error_message": "No hotels found in London. Try Paris or Tokyo."}`
- Agent apologizes politely
- Agent suggests available destinations

**What to notice:**
- Error handling is graceful
- Agent doesn't hallucinate hotel data for unsupported city
- Clear guidance on what destinations are available
- Professional tone maintained even with errors

---

### Test 4: Budget calculation only

**Prompt:**
> Calculate trip to Tokyo starting yesterday and planning to stay 1 night

**Expected behavior:**
- Agent calls `calculate_trip_budget(flight_price=450, hotel_price=150, num_nights=4)`
- Tool returns breakdown
- Agent presents: Flight $450 + Hotel $600 (4 nights × $150) = Total $1,050

**What to notice:**
- Agent selected the right tool for the task
- Didn't unnecessarily call search tools
- Tool focused on one clear task (calculation)
- Breakdown helps user understand the total