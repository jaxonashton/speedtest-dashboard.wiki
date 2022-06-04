To customize how the server name is displayed, we'll use Grafana's [value mapping](https://grafana.com/docs/grafana/latest/panels/format-data/about-value-mapping/) feature.

Value mapping allows us to take a given input value, and if that value matches, provide a given output instead of the original value. For example:

> If server ID value equals `9840`, then display `Comcast - New Castle, DE` instead of the value.

To do this in Grafana:

1. Hover over **Test Server** and press **e**, or click **Test Server** and select **Edit**.

   ![Screenshot at Jun 04 15-37-46](https://user-images.githubusercontent.com/3246415/172023161-7e11b16b-9f19-4696-a1f3-1d930dae3f4f.png)

2. In the Panel Options sidebar on the right, scroll down to the "Value Mappings" section, and click on the **Edit value mappings** button:

   ![Screenshot at Jun 04 15-40-06](https://user-images.githubusercontent.com/3246415/172023221-ca6436a4-aa59-4d97-8174-1dea52b17b95.png)

3. For the purposes of this widget, the *value* will be the four or five-digit server ID, and the *display text* can be the server name or anything else you'd like. Optionally, you can specific a color as well.

   ![Screenshot at Jun 04 15-42-59](https://user-images.githubusercontent.com/3246415/172023291-6e877e4c-a8b2-4ab8-ad82-6dcae41c495b.png)

4. When you're finished editing, click **Update**. Don't forget to also click *Save* in the widget editor to save your changes.

5. Click the disk icon on the dashboard to save your changes, otherwise it will reset on next load.

   ![Screenshot at Jun 04 15-44-32](https://user-images.githubusercontent.com/3246415/172023351-cb19e21c-b360-4d2d-92a8-3580a4c2bb8a.png)



