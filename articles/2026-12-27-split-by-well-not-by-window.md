# Split by well, not by window: a browser ML design lesson

**AliceLabs LLC | 27 December 2026**

A telemetry dashboard can look convincing even when its validation is misleading. If we slice one time series into hundreds of overlapping windows and randomly distribute the windows between training and validation, two nearly identical sequences can end up on opposite sides of the split. The measured error may then tell us more about familiarity with that asset than generalization to another asset.

That is why the VIGÍA ML demonstration groups its synthetic data by well before producing model-specific datasets.

## One group, one partition

```mermaid
flowchart TB
    S["Seeded synthetic well simulator"] --> G["Whole-well group assignment"]
    G --> T["Training wells only"]
    G --> V["Validation wells only"]
    T --> A["Forecast, normal and labelled windows"]
    V --> B["Separate validation windows"]
    A --> M["TensorFlow.js training"]
    B --> E["Validation metrics"]
    M --> E
    M --> I["Browser inference"]
    F["Statistical fallback"] --> I
    E -. "Review, not a field certification" .-> R["Human interpretation"]
    I --> R
```

*Conceptual diagram of the implementation; it is not a screenshot or evidence of field performance.*

The [dataset generator at the inspected revision](https://github.com/alicelabs-llc/vigia-ml/blob/a7a1c0b432f146f2db45b3bb7d0be7919281d621/src/lib/ml/dataGen.ts#L185-L278) assigns every fifth simulated well to validation. Within each group it produces forecasting inputs and later target values, normal segments for reconstruction, and labelled segments for classification. The same group decision applies to all three. Training order is shuffled after partitioning.

In the full configuration, the current code constructs 12 normal wells plus 10 wells for each of four injected fault classes. That is 52 synthetic wells, with 11 indices assigned to validation and 41 to training. The counts refer to simulated groups, not independent field measurements. Reduced CPU mode changes the group count.

## Keep the interface honest while learning

A browser is not a dedicated ML server. The [engine](https://github.com/alicelabs-llc/vigia-ml/blob/a7a1c0b432f146f2db45b3bb7d0be7919281d621/src/lib/ml/engine.ts#L244-L292) trains on batches, disposes batch tensors, yields to the interface periodically, checks cancellation and enforces a time budget between epochs. Its WebGL check also has a CPU fallback. The dashboard can use statistical methods while a model is not ready. These are design choices, not universal latency guarantees.

## What the split does and does not establish

- A whole-well split avoids sharing overlapping windows from the same simulated well across the two partitions.
- A seeded generator makes the dataset construction inspectable. It does not establish that a simulation represents real field conditions.
- Model validation is not an independent site acceptance test. The current classifier also repeats selected saturated-regime windows in both partitions, so window-level accuracy should not be interpreted as an equally weighted estimate over independent wells.
- A more demanding evaluation would reserve an untouched set of well groups, report per-well errors and class-wise performance on unreplicated validation windows, and evaluate only after the model choices have been fixed.
- Operational recommendations must not be treated as instructions for a live well. The demo uses synthetic telemetry; field deployment would require qualified engineering review, representative data, calibration and separate safety validation.

The lesson extends beyond gas telemetry: whenever multiple observations come from the same machine, patient, tenant or sequence, define the independent group before splitting data.

**Sources and demo:** [VIGÍA ML repository](https://github.com/alicelabs-llc/vigia-ml) · [synthetic browser demo](https://alicelabs-llc.github.io/vigia-ml/) · [TensorFlow.js API](https://js.tensorflow.org/api/latest/).

*Source inspection and diagram, not a new benchmark or a claim of production use.*
