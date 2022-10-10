# Using the btools vulnerability script
## Functions:
### btools.BtColor
* color (tuple) | these numbers will be used in brickcolor.new
### btools.CheckHttp
* no arguments required
### btools.SetShiftlockEnabled
* enabled (boolean) | this will define if shiftlock is disabled or enabled
### btools.new
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* parent (instance) | pretty self explanatory
* cf (cframe or vector3) | pretty self explanatory
### btools.destroy
* data (tuple) | this will be the affected instances
### btools.undestroy | idk why this exists but it does
* data (tuple) | this will be the affected instances
### btools.Color
* data (table) | this will be the affected instances
* color (color3 or brickcolor) | pretty self explanatory
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.Move
* data (table) | this will be the affected instances
* cf (cframe or vector3) | pretty self explanatory
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.Resize
* data (table) | this will be the affected instances
* size (vector3) | pretty self explanatory
* cf (cframe or vector3) | pretty self explanatory
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.Rotate
* data (table) | this will be the affected instances
* ori (cframe) | this is the cframe (doesn't need to be specifically rotation)
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetPartProperty
* WARNING: THE NAME IS DECIEVING NOT ALL PROPERTIES ARE ACCESSIBLE
* data (table) | this will be the affected instances
* properties (table) | this will be the data properties
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.newmesh
* data (table) | this will be the affected instances
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.newtexture
* data (table) | this will be the affected instances
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* properties (table) | this will be the data properties
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.Weld
* data (table) | this will be the affected instances
* main (instance) | this is the main instance (i have nothing to describe it)
### btools.newlight
* data (table) | this will be the affected instances
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.neweffect
* data (table) | this will be the affected instances
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetAnchored
* data (table) | this will be the affected instances
* anchor (boolean) | determines if its anchored or not
### btools.SetCanCollide
* data (table) | this will be the affected instances
* cc (boolean) | determines if its cancollide or not
### btools.SetEffectProperties
* data (table) | this will be the affected instances
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* properties (table) | this will be the data properties
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetLightingProperties
* data (table) | this will be the affected instances
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* properties (table) | this will be the data properties
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetTextureProperties
* data (table) | this will be the affected instances
* typ (string) | to get the types use the second returned argument from the loader (Classes)
* properties (table) | this will be the data properties
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetMeshProperties
* data (table) | this will be the affected instances
* properties (table) | this will be the data properties
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetName
* data (table) | this will be the affected instances
* name (string) | pretty self explanatory
### btools.Clone
* data (table) | this will be the affected instances
* parent (instance) | pretty self explanatory
### btools.Export
* data (table) | this will be the affected instances
### btools.SetSurface
* data (table) | this will be the affected instances
* surfaces (table) | pretty self explanatory
* al (boolean) | means anti lag to prevent the loop from lagging your client if its too big
### btools.SetLocked
* data (table) | this will be the affected instances
* locked (boolean) | pretty self explanatory