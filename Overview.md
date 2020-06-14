# Overview

This page covers the four main components of GUIs in Oak Tree: `Control`s, `ControlStyle`s, `ControlGui`, and `Theme`s.

## Controls

Controls are the building blocks of your GUI and each control is specialized for certain tasks. The base control class is aptly named `Control` and provides basic positioning and size logic. Many subclasses of `Control` exist, such as `ButtonControl` for creating buttons and `GridPanelControl` for arranging children in a grid. It is also possible to extend an existing control and create your own if the existing ones do not entirely suit your purpose.

## Control Styles

`ControlStyle`s provide rendering logic for your `Control`s. Each control can have a base `ControlStyle` while subclasses may have multiple styles, such as `HoverControl` having a style for when hovered over or `SliderControl` having a separate style for its slider. Oak Tree currently provides `ColorControlStyle`, `TextureControlStyle`, `ItemControlStyle` and `NinePatchControlStyle` out of the box.

## Control Gui

`ControlGui` implements logic for handling an entire tree of `Control`s such as z-sorting so that you don't have to handle implementing that logic yourself.

## Themes

`Theme`s are a collection of styles that can be applied a `ControlGui`, which will allow the styles to be applied to all controls in your GUI. Strictly speaking, they are not necessary but save you a lot of manual work. Oak Tree also provides a helper function for creating a vanilla style which is based off of the vanilla Minecraft GUIs, though it is incomplete at the moment.