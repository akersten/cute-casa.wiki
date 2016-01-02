# Session Variables

Session variables are used to keep track of data for the current browser instance (session) of a user. Many of these variables are loaded when a user logs in.

## Usage

Session variables are accessible in both code and templates.

### From Code

```python
session['variableName'] = value    # set a session variable
value = session['variableName']    # get a session variable
```

### From Templates

    {{ session['variableName'] }}

## List of Session Variables

A list of all session variables follows. The **Set By** column indicates where the variable is initialized, after which point it is available for the client session. **Always Set?** indicates whether a variable might not be set - maybe the item is optional, or other circumstances - explained in the description.

### Basic User Information

| Variable | Set By | Always Set? | Description |
|----------|--------|-------------|-------------|
| logged_in | Login | Yes         | Whether the user is logged in. `True` if this is a valid user session, not set otherwise. |
| username  | Login | Yes         | The user's login username. |
| displayname | Login | Yes       | The user's preferred name. |
| id | Login | Yes | The user's ID. |
| email | Login | Yes | The user's email. |
| cellphone | Login | No | The user's cell phone number. Optional information. |
| admin    | Login  | Yes | Whether the user is a CuteCasa admin, and can access log viewers, instance configuration, etc. `True` if so, `False` otherwise. |

### Household Information

These variables relate to the current household that the user is viewing and are set when the user selects the house at the household select screen (or automatically by the household select pass-through, when a user only belongs to one household).

| Variable | Set By | Always Set? | Description |
|----------|--------|-------------|-------------|
| householdId | Household Select | Yes | The id of the current household. |
| householdName | Household Select | Yes | The nickname of the current household. |
| householdType | Household Select | Yes | The type of the current household. 1 for apt and 2 for house. |
| householdRelation | Household Select | Yes | The relation of the current user to this household. 1: Member; 2: Admin; 3: Pending Approval |

