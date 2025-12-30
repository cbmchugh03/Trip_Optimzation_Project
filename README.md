# Optimizing NFL Game Travel Using Multi-Objective Linear Programming


## Project Overview

This project formulates and solves an **optimization problem** to
determine the **optimal NFL games to attend over the course of a
season**, subject to real-world travel, cost, and experience
constraints.

Rather than planning a single trip, this project models a **season-long
travel plan** in which a fan attends **10 NFL games** across different
cities while balancing:

- Total travel cost  
- Average fan enjoyment  
- Ticket prices  
- Stadium environment  
- City appeal and amenities

The solution identifies which games to attend and which to exclude,
given user-defined constraints and preferences.

------------------------------------------------------------------------

## Why This Project Matters

This project is important because it demonstrates how **optimization
techniques can be applied to real consumer decision-making problems**,
such as trip planning.

Key motivations include:

- Showing how people can plan **experience-driven trips** under budget
  constraints  
- Demonstrating how preferences (fan enjoyment, weather, city appeal)
  can be quantified  
- Highlighting how **multi-objective optimization** helps balance
  competing goals  
- Providing insight into how teams or cities could improve aspects of
  the fan experience to attract out-of-town visitors

As a football fan, this project was personally interesting because it
answered the question:  
\> *If I were to attend NFL games across the country, what would my
optimal route actually look like?*

------------------------------------------------------------------------

## Tools & Techniques

- **Platform:** Microsoft Excel  
- **Methodology:** Multi-Objective Linear Programming (MOLP)  
- **Solver:** Excel Solver  
- **Data Sources:**
  - Flight pricing estimates
  - Lodging cost estimates
  - Ticket prices
  - Concession prices (beer + hot dog)
  - Fan enjoyment ratings (Stadium Journey FanFare)
  - City characteristics (weather, beach access)

Excel was used to manage overlapping constraints and objectives that
would be extremely difficult to solve manually.

------------------------------------------------------------------------

## Problem Formulation

### Objective

Select **10 NFL games** (from the top 20 teams by power ranking) that:

- **Minimize total travel cost**
- **Maximize average fan enjoyment**

Because these objectives conflict, a **multi-objective optimization
approach** was required.

------------------------------------------------------------------------

### Why Multi-Objective Linear Programming?

A MOLP approach was used because:

- There are **two competing objectives**
- Many qualitative factors (fan experience, city enjoyment) must be
  quantified
- Constraints overlap and interact in non-obvious ways
- Manual trial-and-error would be inefficient and unreliable

The solver minimizes the **maximum weighted deviation** between
objectives, producing a balanced and realistic solution.

------------------------------------------------------------------------

## Constraints & Assumptions

### Key Constraints

![Model Constraints Screenshot](images/image3.png)

- Attend **exactly 10 games**
- Visit **at least 7 stadiums** with fan enjoyment ≥ 4.0
- Visit **no more than 2 stadiums** with fan enjoyment \< 3.5
- Visit **at least 1 beach city**
- Avoid heavily snowy environments
- Ticket prices must remain within acceptable bounds
- Limit total spending across all trips

------------------------------------------------------------------------

### Modeling Assumptions

- **Travel Origin:** JFK Airport  
- **Flight Costs:** Cheapest round-trip NYC → destination (Jan 11–13
  sample dates)  
- **Lodging Costs:**
  - 2 nights  
  - Cheapest 3+ star double room  
  - Cost split for one person  
- **Concessions:**
  - 1 beer + 1 hot dog (most common purchase)  
- **Fan Enjoyment Scores:**
  - Stadium Journey FanFare (2023), based on:
    - Atmosphere
    - Food & beverage
    - Neighborhood
    - Accessibility
    - Value

------------------------------------------------------------------------

## Optimization Model Overview

![Model Overview Screenshot](images/image1.png)

*Figure: Excel-based MOLP model with objectives, constraints, and
decision variables.*

The model includes:

- Binary decision variables for each city
- Cost and enjoyment metrics per destination
- Logic constraints enforcing trip rules
- Weighted deviations to balance objectives

------------------------------------------------------------------------

## Results & Optimal Solution

![Optimal Solution Screenshot](images/image2.png)

*Figure: Solver output identifying the 10 optimal NFL games.*

### Summary of Results

- **Total Cost:** \$2,735.50  
- **Average Fan Enjoyment:** 68.24  
- **Average City Enjoyment (Baseline):** ~67

### Selected Cities

The optimal solution includes trips to:

- Pittsburgh  
- Baltimore  
- Houston  
- Seattle  
- Tampa Bay  
- Glendale (Arizona)  
- Atlanta  
- Indianapolis  
- Cincinnati  
- Miami

------------------------------------------------------------------------

### Additional Insights

- **Highest Ticket Price:**
  - Pittsburgh (\$147)
- **Highest Fan Enjoyment:**
  - Baltimore (4.71)
- **Most Expensive Concessions:**
  - Seattle (\$19.03 for a beer + hot dog)

This solution balances affordability while maintaining a strong overall
fan experience.

------------------------------------------------------------------------

## Interpretation & Real-World Impact (Why)

This project shows how optimization can be used beyond finance or
operations:

- Fans can **customize trips** based on budget or preferences  
- Travelers can explore trade-offs between **cost and experience**  
- Teams can identify **which aspects of fan experience matter most** for
  attracting visitors  
- Cities can assess how amenities influence tourism decisions

The model is flexible and can be easily adapted for different users or
goals.

------------------------------------------------------------------------

## Limitations & Future Extensions

### Current Limitations

- Only considers the **top 20 teams**
- Does not account for **all 32 NFL cities**
- Travel assumed to be **air-based only**
- Schedule timing constraints are simplified

------------------------------------------------------------------------

### Possible Extensions

- Include all 32 NFL teams  
- Add driving-distance optimization  
- Add playoff-contender constraints  
- Introduce time-window scheduling  
- Customize weights based on user preferences

------------------------------------------------------------------------

*This project demonstrates how multi-objective optimization can be
applied to real-world experience planning, balancing cost, enjoyment,
and personal constraints in a structured and interpretable way.*

## Author

- **Connor McHugh**
