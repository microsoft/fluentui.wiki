**This page contains notes about the process of moving the Fluent styles from the fluent-theme package into the components themselves. It is not likely to be relevant for consumers of Fabric.**

----------

## Step 1
Add Customizer wrapper to each jest test for matching snapshots and pass to it the FluentCustomizations object imported by file path from the fluent-theme package. 

## Step 2
Run the npm run update-snapshots. This will update the snapshots to look exactly like if the fluent styles were applied already. 

## Step 3
Remove everything added in step 1 and if running  npm run start-test ComponentName from within office-ui-fabric-react package directory the test should fail. You can leave these test running and start moving the styles until you get a passing test.  

After getting myself through more components one important thing to keep in mind is that sometimes the failing test does not necessarily mean the styles are not correct. They are useful just as a reference to know what still differs. In the  fluent-theme package some overrides were done but are not necessary when porting them directly to OUFR styles. So in this case I would recommend having the design redlines open to compare them along with the styles being moved (link to sketch file). 

## Step 4
Try to extract all the tokens you might think should exist in a component style to the top of the getStyles function (this will help out when we do the Slots and Tokens conversion). See example here: 

## Step 5
In the process of moving the styles pay attention to the instances where semanticColors are used in the current MDL2 styles (like in step 4). If you see an override of that style in the fluent-theme package, most of the time it means that the semanticColor slot is not mapped to the correct fluent palette color according to the design redlines. In this case instead of updating the semanticColor slots of the theme (which should be done as a separate effort in the future with the participation of a designer) we can assign to these tokens the palette colors (as you see in the overrides in the fluent-theme package) and leave a TODO comment like this: 

 
## Step 6
When all the changes in fluent-theme package have been ported to the component styles would be recommended to have a pass in inspecting and comparing the component in devTools with the redlines in the toolkit (link to sketch file). 

## Step 7
When all done move the respective component story in apps/vr-tests from stories_temp directory back to stories directory and make sure the screener test is passing. Keep in mind that for stories that use components composed of multiple Fabric controls screener will show a changed story even though the component you moved styles for is correct. In this case you should add that specific component to the PR so the screener passes completely. Ignoring it or accepting the screenshot is not a good idea and might cause some conflicts later when you get to that component. The one exception to this rule is Button because we expect the new Button from experiments to get in Fabric 7.0 so we will fluentize it at that moment. To exemplify what I just said above consider this scenario: 
 

Here I have a screener test failing for Breadcrumb even though it's not complaining about the Breadcrumb styles but instead it shows us that the ContextualMenu is not matching the snapshots. 