Users can create custom planning views for different sub-systems (science, engineering, thermal, etc.), where only activities and states for those sub-systems are visualized. This is done through a mission-authored JSON file. The format of that file is the subject of this document.

The planning UI consists of panels. Each panel has a following interface:

```ts
interface Panel {
  bands?: Band[];
  constraintViolations?: Violation[];
  id: string;
  iframe?: {
    src: string;
  };
  menu?: PanelMenuItem[];
  table?: {
    columns: string[];
    type: 'activity';
  };
  title: string;
  type: 'iframe' | 'table' | 'timeline';
  verticalGuides?: Guide[];
}
```