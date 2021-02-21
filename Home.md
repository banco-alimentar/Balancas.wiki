Welcome to the Balancas wiki!

# Food Bank Campaigns
Two times per year the food bank implements their food donation campaign. This happens in May and December. People are invited to donate food when they go to the [[supermarket|Supermarket List]], and that food is then delivered to the food bank where it is stored. The food bank needs to track the weight of deliveries for reporting and controlling. The food is weighted at the entrance of the warehouse (front scale), and at the back after it is split per [[Food Types]] (back scale).

## Table of Content

* [Overview of current process](#Overview-of-current-process)
* [Project to develop](#Project-to-develop)
  * [Front scale Requirements](#Front-scale-Requirements)
  * [Back scale Requirements](#Back-scale-Requirements)
  * [Reporting Requirements](#Reporting-Requirements)
  * [Technology](#Technology)
* [Data Catalogues](#Data-Catalogues)

# Overview of current process
The vans that collect donations from the supermarkets unload the contents to crates. These crates then wait to be weight and enter the "triage" process.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_152432.jpg" width="600" alt="Crates at warehouse entrance" />

According to where the van came from, a label is attached to the crate identifying the supermarket and it's internal code.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_152442.jpg" width="600" alt="Crates with label" />

These labels are previously created and need to be ready to be added to the crate:

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_153211.jpg" width="400" alt="label" />

The crates are then brought to the weight station for measurement. We can measure one at a time, or two at once

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_170115.jpg" width="300" alt="One crate" />
<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_171923.jpg" width="300" alt="Two Crates" />

The volunteer that is managing the weight station uses a 10+ year old desktop software developed in VB6 that takes the input of the weight and the supermarket:

<a href="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_154800.jpg"><img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_154800.jpg" width="300" alt="Software" target="_blank"/></a>

The person needs to look at the scale and check the weight, and according to the type of crate, needs to calculate the net weight, deducting the weight of the crate which depends on it's type:

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_164614.jpg" width="300" alt="Software" />

The crate then goes to the _triage corridor_ and all it's contents are split per type of food. Rice to one side, sugar to another, etc. At the other side of the _triage corridor_ we have crates with one type of food, that also need to be weighted.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/20190525_183816.jpg" width="300" alt="Software" />

For the "Back Scale", the volunteers use an [Excel file](https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Files/Dezembro_2018_%20Etiquetas.BalancaFundo.zip) to track the weights, to produce the summary label to be attached to the crate and to report the total amounts per food type. 

Once again the crate is weighted on the scale, the weight is added to the excel, and the excel is used to produce a label that is printed and attached to the crate that will then go to storage.

<img src="https://github.com/banco-alimentar/Balancas/blob/main/Wiki/Images/WeightFundo.png" width="500" alt="Back Scale Label" />

# Project to develop
The goal is to modernize the whole process, with the development of a new software solution and improved processes.

## Front scale Requirements
Moving forward we would like to use QR codes to identify each Crates. Ahead of time each crate will have an associated QR code. Since a crate is used multiple times during the campaign, we need to identify from what supermarket it load came from. That association needs to be made when good are unloaded from the van.

* Authenticate users against Azure AD of the food bank. Authorization based on AD group.
* Attach crate to supermarket (Only specific users can perform this) 
  * when unloading the van, we scan the crate's QR code and we select from a drop down the supermarket (or enter manually it's code ) that the driver tells us.
* Manage weight (Only specific users can perform this) 
  * Add data:
    * Manually: input weight, supermarket code and crate type
    * [Option] use camera to scan supermarket QR code.
    * [Option] Using [Microsoft Custom Vision](https://azure.microsoft.com/en-us/services/cognitive-services/custom-vision-service/) - take a picture of the crate and the scale and automatically depict the QR code, the number on the scale and the type of crate.
  * be able to update/delete latest inputs by this user (last 3).
  * each addition should log the user that performed it.
  * Publish weight to Twitter with Total of this weight, total of the day and total of the campaign. (make it possible for volunteers that are responsible for a supermarket to follow the weights via twitter).
* Settings page should allow to
  * manage crate weights (that need to be deducted from weight in order to get the net weight).

## Back scale Requirements
* Authenticate users against Azure AD of the food bank. Authorization based on AD group.
* Add data by
  * input weight, Food type
  * [Option] Using [Microsoft Custom Vision](https://azure.microsoft.com/en-us/services/cognitive-services/custom-vision-service/) - take a picture of the crate and the scale and automatically depict the food type and weight.
* be able to update/delete latest inputs by this user (last 3).
* each addition should log the user that performed it.
* Be able to print the crate label
* Publish weight to Twitter
* Settings page should allow to
  * manage crate weights (that need to be deducted from weight in order to get the net weight).

## Reporting Requirements
Reporting could be done via Power Bi or a custom website.
* Should be publicly available
* Total weight from front scale, for this campaign
* Total weight per supermarket, per day, per campaign.
* Total weight per food type, per day, per campaign.
* Past Campaigns (nice to have)
  * compare this campaign with the campaign during same period last year and previous years.
  * implement a series of reports that are currently supported in Excel. Move them to Power PI, make them public.

* Enable notifications when there are additions. Could be per supermarket, per scale (back or front).
## Technology
The project should be developed in PowerApps, or Xamarin so it works on Mobile phones (to reduce the need to have a working PC for the front scale).
Database is Azure SQL.

# Data Catalogues
* [[Supermarket-List]]
* [[Food Types]]