# Critical Use Cases

The idea of defining critical use cases is to make everyone aware of the most important workflows of the application. This means if you are working in or around these areas be extra mindful and think about how testing will be handled to ensure these workflows do not break upon feature release. 

## Account Signup
_Scenario_ I sign up for a Cube Cobra Account<br>
_Background_ I am not logged into an account<br>

_When_ I click `Register`<br>
_Then_ the Registration screen is loaded<br>
_And_ I enter my information<br>
_And_ I click `Register`<br>
_Then_ the Login screen is loaded<br>
_And_ I am able to login<br>

## Create New Cube
Scenario I create a new Cube<br>
Background I am logged into Cube Cobra<br>

When I click `Create New Cube`<br>
Then the Create Cube modal is displayed<br>
And I enter my cube name and click `Create`<br>
Then the cube overview page is displayed<br>

## Manually Add Card To Cube
Scenario I manually add a card to my cube list<br>
Background I am logged into Cube Cobra and have previously created a cube<br>

When I click `Your Profile`
Then my previously created cubes are displayed<br>
And I click `View` on a cube list<br>
Then the Cube Overview Page is displayed<br>
And I click `List`<br>
And I click `Add/Remove`<br> 
And I enter a card name<br>
And I click `Just Add`<br>
And I click `Save Changes`<br>
Then I see an update confirmation<br>

## Bulk Upload Cards To Cube
Scenario I manually add a card to my cube list<br>
Background I am logged into Cube Cobra and have previously created a cube<br>

When I click `Your Profile`<br>
Then my previously created cubes are displayed<br>
And I click `View` on a cube list<br>
Then the Cube Overview Page is displayed<br>
And I click `List`<br>
And I click `Bulk Upload`<br>
And I click `Attach A File`<br>
And I attach a supported file<br>
Then I see the Confirm Upload screen<br>
And I click `Save Changes`<br>
Then I see the List confirmation page<br>

