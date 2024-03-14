# Factions

What would we have without factions? A dull monotonous political landscape. Factions are the groups that vie for power in your world. Guilds, governments, and gangs can all be considered factions.

## Schema

```pgsql
CREATE TABLE faction(
    id SERIAL PRIMARY KEY,
    faction_name VARCHAR(255),
    faction_description TEXT,
    goals TEXT,
    faction_values TEXT,
    faction_income_sources TEXT,
    faction_expenses TEXT
);
```

## id
As any ID in PostgreSQL, this one is auto generated.
## faction_name
The name of the faction. NOTE: this is the Proper Name
## faction_description
Here you can give a general overview of the faction.
## goals
Why is the faction together? What are they trying to accomplish?
## faction_values
What is important to this faction? Loyalty? Power?
## faction_income_sources
Where is the money coming from?
## faction_expenses
Where is the money going?

