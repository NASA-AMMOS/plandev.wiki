## Overview

Users can create custom planning views for different sub-systems (science, engineering, thermal, etc.), where only activities and states for those sub-systems are visualized. This is done through a mission-authored JSON file. The format of that file is the subject of this document.

The planning UI consists of panels, and each `Panel` has a following [interface](https://www.typescriptlang.org/docs/handbook/interfaces.html):

```ts
interface Panel {
  bands?: Band[]; // For type 'timeline'
  id: string; // Required unique ID
  iframe?: { // For type 'iframe'
    src: string; // Source URL for the iframe
  };
  table?: { // For type 'table'
    columns: string[]; // Table columns
    type: 'activity'; // Only 'activity' typed tables are allowed right now
  };
  title: string; // Title of the panel
  type: 'iframe' | 'table' | 'timeline'; // Type of the panel
}
```

There are currently three types of supported panels: iframe, table, and timeline. To create an iframe panel, you need to supply the optional `iframe` property of the panel. To create a table panel, you need to supply the optional `table` property of the panel. To create a timeline panel, you need to supply a list of bands in the optional `bands` property of the panel. The following sections will detail how to create each of these panel types.

## Timeline Panel

To create a timeline panel you need to specify `type: "timeline"`, a unique `id`, a `title`, and a list of `bands`. Here is the minimum JSON needed to specify a timeline panel:

```json
{
  "bands": [],
  "id": "panel0",
  "title": "My First Panel",
  "type": "timeline"
}
```

To visualize data in a timeline you need to add band objects to the `bands` array. A band as a layered visualization of time-ordered data. Each layer of a band is specified as an object of the `subBands` array. The interfaces for a `Band` and `SubBand` are as follows:

```ts
interface Band {
  height?: number;
  id: string;
  subBands: SubBand[];
  yAxes?: Axis[];
}

interface SubBand {
  chartType: 'activity' | 'line' | 'x-range';
  color?: string;
  filter?: {
    activity?: {
      type?: string;
    };
    state?: {
      name?: string;
    };
  };
  id: string;
  type: 'activity' | 'state';
}
```

