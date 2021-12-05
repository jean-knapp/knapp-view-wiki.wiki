# Base properties

* **type**
  *  _Default_: string

* **name**: the name of the entity property.

* **title**: the label of the property in the entity panel.
  * _Default_: ""

* **description**: the text in the tooltip in the entity panel.
  * _Default_: ""

* **defaultValue**: LEGACY default value of entities.
  * _Default_: null

* **readonly**: If false, the property value can't be edited through the entity panel.
  * _Default_: false

* **items**:

* **dictionary**:

# Specific properties

* **heightReference**: If true, there will be a height reference setting in the input.
  * _Default_: true
  * _Used by_: Height

* **relativeDir**: The root relative path of the asset picker.
  * _Default_: ""
  * _Used by_: Raster, Vector, Model

* **format**: The date format.
  * _Default_: ""
  * _Used by_: Datetime

# Control types

## flow

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.FlowEdit]]

Example:

`<Property type="flow" name="ClimbFlow" title="Fuel flow" description="The aircraft climb fuel flow in this segment." defaultValue="100"/>`

## weight

Control: [[WeightEdit|KnappView.WinForms.Views.Inputs.WeightEdit]]

Example:

`<Property type="weight" name="Fuel" title="Fuel" description="The fuel consumed in this segment." readonly="true"/>`

## speed

Control: [[SpeedEdit|KnappView.WinForms.Views.Inputs.SpeedEdit]]

Example:

`<Property type="speed" name="ClimbSpeed" title="Speed" description="The aircraft climb speed in this segment." defaultValue="100"/>`

## model

Control: [[ModelEdit|KnappView.WinForms.Views.Inputs.ModelEdit]]

Example:

`<Property type="model" name="Model" title="Symbol" description="The waypoint symbol." defaultValue="Routes/Control"/>`

accepts entityInterfaceProperty.Value.RelativeDir

## raster

Control: [[RasterEdit|KnappView.WinForms.Views.Inputs.RasterEdit]]

Example:

`<Property type="raster" name="ImagePath" title="Raster" description="The file path." defaultValue="Triangle"/>`

accepts entityInterfaceProperty.Value.RelativeDir

## vector

Control: [[VectorEdit|KnappView.WinForms.Views.Inputs.VectorEdit]]

Example:

`<Property type="vector" name="ImagePath" title="Vector" description="The SVG file." defaultValue="Triangle"/>`

accepts entityInterfaceProperty.Value.RelativeDir

## entity

Control: [[EntityEdit|KnappView.WinForms.Views.Inputs.EntityEdit]]

Example:

`<Property type="entity" name="NextWaypoint" title="Next Waypoint" description="The next waypoint."/>`

## coordinate

Control: [[CoordinateEdit|KnappView.WinForms.Views.Inputs.CoordinateEdit]]

Example:

` <Property type="coordinate" name="Location" title="Location" description="The entity location, if it's physical."/>`

## height

Control: [[HeightEdit|KnappView.WinForms.Views.Inputs.HeightEdit]]

Example:

`<Property type="height" name="MORA" title="MORA" description="The cruise height." defaultValue="0"/>`

Control: [[HeightReferenceEdit|KnappView.WinForms.Views.Inputs.HeightReferenceEdit]]

accepts entityInterfaceProperty.Value.HeightReference

## distance

Control: [[DistanceEdit|KnappView.WinForms.Views.Inputs.DistanceEdit]]

Example:

`<Property type="distance" name="TargetDistance" title="Distance" description="The distance to the target." readonly="true"/>`

## heading

Control: [[HeadingEdit|KnappView.WinForms.Views.Inputs.HeadingEdit]]

Example:

`<Property type="heading" name="Heading" title="Heading" description="The heading from the end of the turn to the next waypoint." readonly="true"/>`

## stopwatch

Control: [[StopwatchEdit|KnappView.WinForms.Views.Inputs.StopwatchEdit]]

Example:

`<Property type="stopwatch" name="Time" title="Time" description="The time to fly this segment." readonly="true"/>`

## color

Control: ColorPickEdit

Example:

`<Property type="color" name="FillColor" title="Color" description="The model color."/>`

## integer

Control: SpinEdit

Example:

`<Property type="integer" name="TurnInclination" title="Turn inclination" description="The aircraft turn inclination at the start of this segment, in degrees." defaultValue="100"/>`

## double

Control: SpinEdit

Example:

`<Property type="double" name="SegmentMarkingsTimeInterval" title="SegmentMarkingsTimeInterval" description="" />`

## button

Control: SimpleButton

Example:

`<Property type="button" name="FlyTo" title="Fly To" description="" action="FlyToButton_Click"/>`

## checkButton

Control: CheckButton

Example:

`<Property type="checkButton" name="AddLabel" title="Add Label" action="AddLabelCheck_CheckedChanged" description=""/>`

## datetime

Control: DateEdit

Example:

`<Property type="datetime" name="DateTime" title="Date/Time" description="The date and time at this waypoint."/>`

## boolean

Control: ToggleSwitch

Example:

`<Property type="boolean" name="ResetStopwatch" title="Reset Stopwatch" description="" />`

## string

Control: TextEdit

Example:

`<Property type="string" name="SegmentMarkingsType" title="Segment Markings Type" description="" />`

Type string also accepts a dictionary as options, replacing the TextEdit for a ComboBoxEdit.

Control: ComboBoxEdit

Example:
        `<Property type="string" name="Affiliation" title="Affiliation" description="Affiliation">`
          `<Option value="P">Pending</Option>`
          `<Option value="U">Unknown</Option>`
          `<Option value="A">Assumed Friend</Option>`
          `<Option value="F">Friend</Option>`
          `<Option value="N">Neutral</Option>`
          `<Option value="S">Suspect</Option>`
          `<Option value="H">Hostile</Option>`
          
        `</Property>`