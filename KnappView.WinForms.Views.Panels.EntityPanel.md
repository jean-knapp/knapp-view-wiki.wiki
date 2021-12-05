# Base properties

* type
* name
* title
* description
* defaultValue
* readonly

# Specific properties

* heightReference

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

accepts entityInterfaceProperty.Value.RelativeDir

## raster

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.RasterEdit]]

accepts entityInterfaceProperty.Value.RelativeDir

## vector

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.VectorEdit]]

accepts entityInterfaceProperty.Value.RelativeDir

## entity

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.EntityEdit]]

Example:

`<Property type="entity" name="NextWaypoint" title="Next Waypoint" description="The next waypoint."/>`

## coordinate

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.CoordinateEdit]]

## height

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.HeightEdit]]

Example:

`<Property type="height" name="MORA" title="MORA" description="The cruise height." defaultValue="0"/>`

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.HeightReferenceEdit]]

accepts entityInterfaceProperty.Value.HeightReference

## distance

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.DistanceEdit]]

## heading

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.HeadingEdit]]

## stopwatch

Control: [[FlowEdit|KnappView.WinForms.Views.Inputs.StopwatchEdit]]

## color

Control: ColorPickEdit

## integer

Control: SpinEdit

## double

Control: SpinEdit

## button

Control: SimpleButton

## checkButton

Control: CheckButton

## datetime

Control: DateEdit

## boolean

Control: ToggleSwitch

## string

Control: TextEdit
Control: ComboBoxEdit