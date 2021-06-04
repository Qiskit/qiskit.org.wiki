The [seminar-series page](https://qiskit.org/events/seminar-series) is populated according to an Airtable managed by the IBM Quantum Community Events team. Downloading the list of coming and past seminar series happens once per build, [right before the site generation](https://github.com/Qiskit/qiskit.org/blob/main/nuxt.config.ts#L215).

## Relationships between the UI and the Airtable

The following table summarizes the Airtable columns involved in the generation of the seminar series page. It includes the column name, a description of its function in the UI, and the expected type of values. The picture below displays the different event's fields (in purple), referenced by the summary table (in bold).

<img src="https://user-images.githubusercontent.com/17231966/120776013-106cea80-c524-11eb-931a-5f8f3eeb9f00.png" width="300">

![seminar-series in table](https://user-images.githubusercontent.com/17231966/120775726-c7b53180-c523-11eb-88fe-67ab0b0b7640.png)

| Old column name | New column name | Purpose | Type of the value |
| --- | --- | --- | --- |
| Picture? | Image / Icon | Used as the event picture | An image URL<sup>*</sup>
| Name | Name | Used for the **Event name** | Single text
| Event Location | Event Location | Used for the field **Event location**. Defaults in "TBD" if it's not filled on airtable | Single text
| Start Date |Start Date | Day when the event takes place | Single date
| Institution |Institution | Institution related with the speaker/talk | Single date
| Event Website | Website | Used for the link where we can follow the event | Single text
| Speaker |Speaker (S.S.) | The person who gives the talk | Single date
| PAUL - Seminar Site | Add to Seminar Series Site | Indicates if it should appear in the seminar series' page | Yes/no

<sup>*</sup> The image URL is automatically provided by Airtable when adding an image to a column.

**Important**: Airtable **columns and tables** are **identified by name** so a change in a column or table name will likely break the UI. A change in the type of values for a column could also render the UI useless.