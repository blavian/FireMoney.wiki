<!-- # USER STORIES
## Budget View
## Transaction History
## Profile View with Graph
## Search -->

## 1. User Authentication Stories

### As an unauthenticated user I want to be directed to a login/register page so that I can get an account or login to manage a budget.

- [ ] What information does a user need to provide to create an account?: **A unique username, a unique email and a valid password. Passwords are obscured and must be confirmed to submit for validation.**
- [ ] How is data validated during user sign-ups or logins?: **Frontend JavaScript will detect errors that can be handled on the frontend, e.g. email address, username and password validations. All form data received from the frontend client will undergo route validation.**
- [ ] What happens when a user successfully creates an account?: **They are redirected to the budget (home) view.**
- [ ] Does a user need to login after they register? **NO! They are logged in automatically and then redirected.**
- [ ] What are the URLs for logging in and registration?: **`/login` and `/sign-up`...API routes that handle auth are `/api/auth/login` and `/api/auth/sign-up`**

### As a user who has recently logged in I want to not need to log in every time I navigate to application views and pages so that I can save time and effort while managing my budget.

- [ ] What methods will be employed to accomplish persistent frontend session state?: **Session cookie, managed by Flask.**
- [ ] How does the application authenticate user claims in the session token?: **The frontend can send a GET request to `api/auth` to authenticate the user, provided the request contains the session token. If the token is valid then the user details of the token are sent back to the frontend client. Otherwise the response will be `unauthorized`.**
- [ ] How often will a user need to re-authenticate themselves? **If a session cookie exists and the user accesses an authorized resource then the cookie ought to be "refreshed" at the time of access. From the latest refresh a cookie should exist for no more than 1 hour. At the point of expiration the frontend client should automatically delete the cookie. To prevent use of old cookies to access resources, the session cookie should be assessed for its expiry datetime, which should be encrypted in session cookie.**

## 2. Budget (Home) View Stories

### As a user I want to see some auto-generated budget groups on my very first login so that I can get a feel for how to use my budget right off the rip.

- [ ] At what point are the sample groups and items created?: **At the point of successful registration, immediately prior to redirecting the logged-in user to the budget (home) view.**
- [ ] What automatically-created groups and items will be available to new users?: **Just as an example:**
``` JSON
[
  {
    "id": 12345,
    "title": "Home",
    "items": [
      {
        "id": 12345,
        "title": "Rent",
        "description": "Due at the first of every month",
        "total_budgeted": 1040.00,
        "total_spent": 00.00
      },
      {
        "id": 12346,
        "title": "Groceries",
        "description": "Approximately $100.00 per week",
        "total_budgeted": 400.00,
        "total_spent": 97.22
      }
    ]
  },
  {
    "id": 12346,
    "title": "Auto Bills",
    "items": [
      {
        "id": 12347,
        "title": "Financing",
        "description": null,
        "total_budgeted": 328.77,
        "total_spent": 328.77
      },
      {
        "id": 12348,
        "title": "Insurance",
        "description": null,
        "total_budgeted": 125.25,
        "total_spent": 00.00
      },
      {
        "id": 12349,
        "title": "Registration",
        "description": "Yearly sorrow",
        "total_budgeted": 644.00,
        "total_spent": 00.00
      }
    ]
  }
]
```

## 3. Budget Month Stories
   
### As a user I want to be in the current budget month on my very first login so that I can begin managing this month's budget.

- [ ] How and when is the first month generated in the app?: **The first month is generated on successful user registration immediately prior to creating demo groups and items.**
   
### As a user I want to be able to create next month's budget so that I can plan ahead.

- [ ] What happens when a user selects the next month?: **The user is taken to an empty budget screen with a prompt in the middle asking if the user would like to copy last month's budget. If they select "yes" then the application copies the previous month, including its groups and items, and removes all of the `amount_spent` values to make a new and unedited copy of the previous month's budget.**
- [ ] What happens if a user selects a month that is not adjacent to an active month?: **The frontend application doesn't allow for activating months that are not adjacent to an active month. Because the application requires a previous adjacent active month to copy data, activating isolated months in this manner is prohibited.**
- [ ] Can the user activate more months than only the next month? e.g. if the current month is February then can a user create active months March, April and May?: **Yes. As long as a chain of active months is established left of the newly active month then several months can be active in advance.**
- [ ] Is there a limit to how many months in advance a budget can extend into the future?: **No, however unadvised, there can be unlimited advanced active months in a budget, up to the user's discretion.**
- [ ] Can a user mark an advance active month as inactive?: **No, once a month is created and active it cannot be deleted unless the user is deleted from the system, and cascade deletion removes the related records, i.e. months, groups and items.**

### As a user I want to be able to view other months' budgets so that I can see my spending habits.

- [ ] Where can a user go to select budget months for viewing?: **Budget month links are visible along the top of the budget view.**
- [ ] How many months are viewable in to the user?: **All active and completed months' links are viewable by the user in a scroll component at the top of the budget (home) view. The next inactive available month is visible to the right of the last active month and is available by link to be activated, to either copy the last active month or create an empty active month.**

   <!-- # GROUP
   As a user I want to be able to create new budget groups for active budgets so that I can track specific categorical spending.
        // Button on bottom of group list (budget view) "Create New Group + "
        // Prompt for title of group in popup modal
   
   As a user I want to be able to view all of my budget groups sorted by date created so that I can view them in an organized fashion.

   As a user I want to be able to change the title of a group so that I can rename my group to something more appropriate.
        // User can click on or next to title to edit in place

   As a user I want to be able to delete a group and a groups items so that I can remove unneeded/unused groups from my budget.
        // Groups have a trash bin icon in corner for quick deletion
        // User is prompted to say "yes" or "no" to deleting a group
   
   # ITEM
   As a user I want to be able to create new group items so that I can track spending in subcategories.
        // Modal prompt for new item title and budget amount, description
        // Budget amount on group adjusts to reflect new item
  
  As a user I want to be able to view items in groups ordered by date created ascending so that I can see the most recent items at the bottom of the list.

  As a user I want to be able to view the description of my budget items by hovering my mouse over the item so that I can...
   
  As a user I want to be able to update the title or amount or amount spent of an item so that I can keep information up to date if I change my minds.
        // Edit in place fields for title, budget amount, amount spent
  
  As a user I want to be able to delete budget items so that I can...

  # TRANSACTION HISTORY
  As a user I want to be able to go to a view in the app that displays all of my groups items in a list (ungrouped) -->



   

   


   



   

   




   