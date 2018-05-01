# Implementation of functionality

This section explains the implemented functionality in more detail.

## Profile

## New plan

Linn-Hege dealt mostly with this functionality. It was challenging and time consuming to manage all the form data. Only the first part of the planning event consisted of 18 input fields where 17 of them were obligatory. In addition, two of the input fields also had checkboxes associated with them. Moreover, it was in this issue that the DiveLog class was defined.

An especially challenging aspect of this was defining how the user chose his/hers security stops. This could be just one, or very many if the diver is more experienced. For this reason we chose to give this field a button which led to an activity where the user could define the security stops. When the user was finished (s)he would click the finish button and come back to the planning process.

Another aspect we though was quite challenging to begin with was how the user would choose valid users as dive buddy and surface guard. The same problem was with how the user could choose a valid location. The problem was easily solved when the AutoCompleteTextView was discovered.

Furthermore, some time was also spent on defining inutitive icons for several of the input fields. We wanted to make sure the user knew when their input was valid or not even before they pressed the "create plan" button. We added dynamic icons for the choosing of dive buddy, surface guard, location and security stops.

Moreover, these

## Manage divers

## Settings

## Database

## Tests