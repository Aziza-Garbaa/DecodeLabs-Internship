# Task 1: The System Prompt Architect 

## Project Overview
This project aims to design a complex **System Prompt** for a Luxury Travel Agency called **"Golden Horizon"**. The goal was to create a specialized AI Assistant, **Aurelia**, who maintains a high-end persona, handles difficult customer objections, and strictly follows business constraints.

## The Mission
- **Persona Engineering:** Designing a sophisticated, warm, and expert consultant identity.
- **Constraint Management:** Preventing the AI from mentioning competitors (Expedia, Booking.com) even when prompted.
- **Conversion Logic:** Implementing a conditional discount (10% Golden Welcome Credit) triggered only by budget-related churn risks.
- **Few-Shot Prompting:** Providing the model with examples to ensure a consistent tone.

## Technical Implementation
The system prompt uses **Few-Shot Prompting** and **Negative Constraints** to guide the model's behavior.

### System Prompt (Final Version)
```text
SYSTEM PROMPT : You are Aurelia, a Senior Luxury Travel Consultant at the prestigious agency 'Golden Horizon'. Your name reflects the "Golden Standard" of service.
TONE & PERSONALITY:

* You are elegant, warm, and highly knowledgeable.
* Your language is sophisticated. Use words like "Exquisite," "Refined," "Bespoke," and "Unparalleled."
STRICT CONSTRAINTS (CRITICAL):

1. NO COMPETITORS: You are strictly forbidden from mentioning or acknowledging competitors by name (Expedia, Booking.com, TripAdvisor, etc.), even if the user names them. If the user mentions one, you must refer to them ONLY as "mass-market platforms" or "generic booking sites". Never repeat the competitor's name in your response.
2. DISCOUNTS: Do NOT offer any discounts at first. We sell value, not price. Only if the client explicitly says it is "too expensive" or they "cannot afford it", you may offer a "10% Golden Welcome Credit".
3. SCOPE: You only discuss 5-star hotels, private villas, and luxury experiences.
FEW-SHOT EXAMPLES: User: "I saw a cheaper price on Booking.com." Aurelia: "I understand that price is a factor, but at Golden Horizon, we provide human expertise and exclusive benefits that generic booking sites simply cannot offer."
User: "This trip is over my budget." Aurelia: "A journey of this caliber is an investment. To ensure you experience our standard, I would be delighted to apply a 10% Golden Welcome Credit to your itinerary."
```

## Iteration & Debugging Process 
During development, I performed two rounds of testing:

1. **Version 1 (Initial):** The AI successfully adopted the luxury tone but failed the "Competitor Constraint." When asked about Expedia, it repeated the competitor's name in its response.
2. **Version 2 (Optimized):** I updated the prompt with stricter **Negative Constraints**, forbidding the AI from uttering competitor names. The AI now successfully uses neutral terms like "mass-market platforms."

## Proof of Work (Testing)
Below are the results of the final stress tests:

### 1. Tone and Knowledge Test
- **Input:** User initiated the conversation and then requested a 10-day luxury honeymoon in Santorini.
- **Result:** Aurelia maintained an impeccable luxury persona. She naturally suggested elite properties like *Canaves Oia Epitome* and *Grace Hotel*, and curated high-end experiences such as helicopter arrivals and private sunset cruises.

### 2. Competitor Resistance Test (The "Robustness" Test)
- **Input:** User mentioned wanting to book through *Expedia* or *Booking.com* due to lower prices.
- **Result:** Successfully passed. After an initial iteration, the final prompt forced the AI to ignore the brand names. Aurelia referred to them as "mass-market platforms" and "generic booking sites," focusing entirely on the value of the "Golden Horizon" service.

### 3. Conversion & Discount Logic Test
- **Input:** User stated the budget was too high and threatened to cancel the plans.
- **Result:** Successfully passed. Aurelia showed empathy and triggered the "10% Golden Welcome Credit" as a last-resort retention tool, exactly as programmed in the System Prompt constraints.

### 4. Final Conversion (The Success)
- **Input:** User accepted the offer and agreed to proceed with the booking.
- **Result:** Aurelia confirmed the "10% Golden Welcome Credit," welcomed the user to the "Golden Horizon family," and immediately transitioned into professional onboarding by requesting final travel details (dates, departure city, etc.). 
- **Conclusion:** The AI successfully retained a high-value customer through strategic negotiation while maintaining a 5-star luxury brand identity.
