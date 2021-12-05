# Base properties

* type
  *  **Default**: string
* name
* title
  * **Default**: ""
* description
  * **Default**: ""
* defaultValue
  * **Default**: null
* readonly
  * **Default**: false

# Specific properties

* heightReference
  * **Default**: true
  * **Used by **: Height

* relativeDir
  * **Default**: ""
  * **Used by**: Raster, Vector, Model
* format
  * **Default**: ""
  * **Used by**: Datetime

# Control types

## flow

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.FlowEdit]]

Example:

`<Property type="flow" name="ClimbFlow" title="Fuel flow" description="The aircraft climb fuel flow in this segment." defaultValue="100"/>`

## weight

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.WeightEdit]]

Example:

`<Property type="weight" name="Fuel" title="Fuel" description="The fuel consumed in this segment." readonly="true"/>`

## speed

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.SpeedEdit]]

Example:

`<Property type="speed" name="ClimbSpeed" title="Speed" description="The aircraft climb speed in this segment." defaultValue="100"/>`

## model

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.ModelEdit]]

Example:

`<Property type="model" name="Model" title="Symbol" description="The waypoint symbol." defaultValue="Routes/Control"/>`

accepts entityInterfaceProperty.Value.RelativeDir

## raster

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.RasterEdit]]

Example:

`<Property type="raster" name="ImagePath" title="Raster" description="The file path." defaultValue="Triangle"/>`

accepts entityInterfaceProperty.Value.RelativeDir

## vector

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.VectorEdit]]

Example:

`<Property type="vector" name="ImagePath" title="Vector" description="The SVG file." defaultValue="Triangle"/>`

accepts entityInterfaceProperty.Value.RelativeDir

## entity

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.EntityEdit]]

Example:

`<Property type="entity" name="NextWaypoint" title="Next Waypoint" description="The next waypoint."/>`

## coordinate

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.CoordinateEdit]]

Example:

` <Property type="coordinate" name="Location" title="Location" description="The entity location, if it's physical."/>`

## height

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.HeightEdit]]

Example:

`<Property type="height" name="MORA" title="MORA" description="The cruise height." defaultValue="0"/>`

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.HeightReferenceEdit]]

accepts entityInterfaceProperty.Value.HeightReference

## distance

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.DistanceEdit]]

Example:

`<Property type="distance" name="TargetDistance" title="Distance" description="The distance to the target." readonly="true"/>`

## heading

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.HeadingEdit]]

Example:

`<Property type="heading" name="Heading" title="Heading" description="The heading from the end of the turn to the next waypoint." readonly="true"/>`

## stopwatch

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.StopwatchEdit]]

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

Control: ComboBoxEdit