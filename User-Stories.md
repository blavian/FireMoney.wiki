# USER STORIES
## Budget View
## Transaction History
## Profile View with Graph
## Search

## 1. User Authentication Stories

### As a user... I want... so that I can...
### As an unauthenticated user I want to be directed to a login/register page so that I can get an account or login to manage a budget.

- [ ] What happens when a user successfully creates an account?: **They are redirected to the budget (home) view.**
- [ ] Does a user need to login after they register? **NO! They are logged in automatically and then redirected.**

### Bonus: As an unauthenticated user who forgot their credentials I want to be directed to a reset my credentials view so that I can get back into my account.

## 2. Budget (Home) View Stories

### As a user I want to see some auto-generated budget groups on my very first login so that I can get a feel for how to use my budget right off the rip.

- [ ] What automatically-created groups and items will be available to new users?:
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

   # MONTH
   As a user I want to be in today's month on my very first login so that I can begin managing this month's budget.
        // This month is auto generated on register
   
   As a user I want to be able to create next month's budget so that I can plan ahead.
        // User is prompted to either copy last month's incomplete
        // Python GET current month, groups, items...then remove spent in each item, create new month with id and associated groups and items

   AS a user I want to be able other months' budgets so that I can see my spending habits.
        // Add to view something along the lines of "Budget Complete"

   # GROUP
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
  As a user I want to be able to go to a view in the app that displays all of my groups items in a list (ungrouped)



   

   


   



   

   




   