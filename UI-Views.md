Users can create custom planning views for different sub-systems (e.g. science, engineering, thermal, etc.), where only data (e.g. activities and resources) for those sub-systems are visualized. This is done through custom JSON files (or directly via the UI). The format of a UI View is the subject of this document.

See the [UI view JSON schema specification](https://github.com/NASA-AMMOS/aerie-gateway/blob/develop/schemas/view.json) for the complete set of view object properties and types. For more concrete examples see the [JSON view objects](https://github.com/NASA-AMMOS/aerie/tree/develop/deployment/postgres-init-db/data/ui/views) included in the [default Aerie deployment](https://github.com/NASA-AMMOS/aerie/tree/develop/deployment).

## View

This is the main interface for the planning UI view.

```ts
type ViewActivityTable = {
  columnDefs: ColumnDef[];
  id: number;
};

type ViewIFrame = {
  id: number;
  src: string;
  title: string;
};

type ViewMeta = {
  owner: string;
  timeCreated: number;
  timeUpdated: number;
  version: string;
};

type ViewPlan = {
  activityTables: ViewActivityTable[];
  iFrames: ViewIFrame[];
  layout: Grid;
  timelines: Timeline[];
};

interface View {
  id: number;
  meta: ViewMeta;
  name: string;
  plan: ViewPlan;
}
```

For example, here is a JSON object that implements the `View` interface:

```json
{
  "id": 0,
  "meta": {
    "owner": "system",
    "timeCreated": 1615235211527,
    "timeUpdated": 1615235211527,
    "version": "0.11.1"
  },
  "name": "Example View",
  "plan": {
    "activityTables": []
    "iFrames": [],
    "layout": {},
    "timelines": []
  }
}
```

## View Layout

A planning UI view consists of a layout which describes the different visible components and how they are arranged in rows and columns. The layout follows the `Grid` type definitions:
 
```ts
type GridComponentName =
  | 'ActivityForm'
  | 'ActivityTable'
  | 'ActivityTypes'
  | 'ConstraintEditor'
  | 'Constraints'
  | 'ConstraintViolations'
  | 'IFrame'
  | 'SchedulingEditor'
  | 'Scheduling'
  | 'Simulation'
  | 'Timeline'
  | 'TimelineForm'
  | 'ViewEditor'
  | 'Views';

type GridComponent = {
  activityTableId?: number;
  componentName: GridComponentName;
  gridName?: GridName;
  iFrameId?: number;
  id: number;
  timelineId?: number;
  type: 'component';
};

type GridColumns = {
  gridName?: GridName;
  id: number;
  columns: Grid[];
  columnSizes: string;
  type: 'columns';
};

type GridGutter = {
  gridName?: GridName;
  id: number;
  track: number;
  type: 'gutter';
};

type GridName = 'Activities' | 'Constraints' | 'Custom' | 'Scheduling' | 'Simulation' | 'Timeline' | 'Views';

type GridRows = {
  gridName?: GridName;
  id: number;
  rows: Grid[];
  rowSizes: string;
  type: 'rows';
};

type Grid = GridColumns | GridComponent | GridGutter | GridRows;
```

### Types

There are currently three types of supported sections: `iframe`, `table`, and `timeline`. The following sections will detail how to create each of these section types.

#### Inline Frame (iframe)

The [iframe](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe) section allows you to embed a custom HTML page inside of the section. The `src` property is a URL of the HTML page you are embedding in the section. Here is a basic example of specifying an iframe section:

```json
{
  "id": 0,
  "iframe": {
    "src": "https://iss-sim.spacex.com/"
  },
  "size": 100,
  "type": "iframe"
}
```

#### Table

The `table` section allows you to view data as a table with columns and rows. You can currently only create table sections for activity data. The table object specifies the columns you want to see in your data. For example if you want to see an activities `startTimestamp` property you specify it in the column. There is also a special `select` column that allows the column to be selected. Here is a basic example of specifying a table section:

```json
{
  "id": 1,
  "size": 100,
  "table": {
    "columns": [
      "select",
      "type",
      "startTimestamp"
    ],
    "type": "activity"
  },
  "type": "table"
}
```

#### Timeline

The `timeline` section allows you to specify visualizations of time-ordered data. Here is the interface of a timeline:

```ts
interface Timeline {
  id: number;
  marginLeft: number;
  marginRight: number;
  rows: Row[];
  verticalGuides: VerticalGuide[];
}
```

To visualize data in a timeline you need to add row objects to the `rows` array. A row is a layered visualization of time-ordered data. Each layer of a row is specified as an object of the `layers` array. The interfaces for a `Row` and `Layer` are as follows:

```ts
interface Row {
  autoAdjustHeight: boolean;
  height: number;
  horizontalGuides: HorizontalGuide[];
  id: number;
  layers: Layer[];
  yAxes: Axis[];
}

interface Layer {
  chartType: 'activity' | 'line' | 'x-range';
  filter: {
    activity?: ActivityLayerFilter;
    resource?: ResourceLayerFilter;
  };
  id: number;
  yAxisId: number | null;
}
```

Here is a JSON object that creates a single row with one activity layer. Notice the `filter` property, which is a [JavaScript Regular Expression](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions) that specifies we only want to see `activity` of `type` `.*`. This is a regex for giving all activity types.

```json
{
  "autoAdjustHeight": true,
  "height": 200,
  "horizontalGuides": [],
  "id": 0,
  "layers": [
    {
      "activityColor": "#283593",
      "activityHeight": 20,
      "chartType": "activity",
      "filter": { "activity": { "type": ".*" } },
      "id": 0,
      "yAxisId": null
    }
  ],
  "yAxes": []
}
```

For data that has y-values (for example resource data), you can specify a y-axis and link a layer to it by ID. Here are the interfaces for `Axis` and `Label`:

```ts
interface Axis {
  color: string;
  id: number;
  label: Label;
  scaleDomain: (number | null)[];
  tickCount: number | null;
}

interface Label {
  align?: CanvasTextAlign;
  baseline?: CanvasTextBaseline;
  color?: string;
  fontFace?: string;
  fontSize?: number;
  hidden?: boolean;
  text: string;
}
```

Y-axes are specified in the row separately from layers so we can specify multi-way relationships between axes and layers. For example you could have many layers corresponding to a single row axis.

Here is the JSON for creating a row with two overlaid `resource` layers. The first layer shows only resources with the name `peel`, and uses the y-axis with ID `1`. The second layer shows only resources with the name `fruit`, and uses the y-axis with the ID `2`.

```json
{
  "autoAdjustHeight": false,
  "height": 100,
  "horizontalGuides": [],
  "id": 1,
  "layers": [
    {
      "chartType": "line",
      "filter": { "resource": { "name": "peel" } },
      "id": 1,
      "lineColor": "#283593",
      "lineWidth": 1,
      "pointRadius": 2,
      "yAxisId": 1
    },
    {
      "chartType": "line",
      "filter": { "resource": { "name": "fruit" } },
      "id": 2,
      "lineColor": "#ffcd69",
      "lineWidth": 1,
      "pointRadius": 2,
      "yAxisId": 2
    }
  ],
  "yAxes": [
    {
      "color": "#000000",
      "id": 1,
      "label": { "text": "peel" },
      "scaleDomain": [0, 4],
      "tickCount": 5
    },
    {
      "color": "#000000",
      "id": 2,
      "label": { "text": "fruit" },
      "scaleDomain": [-10, 4],
      "tickCount": 5
    }
  ]
}
```