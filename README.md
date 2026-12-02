# cadence_eork 

    FloorPlan -site CoreSite -d 6250 5150 120 120 120 120
saveIOFile name.pin.io
loadIoFile name.pin.io

go to design browser then select only family related macros and right click go to highlight
writeFPlanScript -fileName macro_location_30_nov.tcl -sections {blocks}


legalizePin -pin * -moveFixedPin 

setPtnPinStatus -pin * -status FIXED      

setInstancePlacementStatus -allHardMacros -Status fixed  


set in_ports    [dbGet -e [dbGet -p top.terms.direction input].name]
set out_ports   [dbGet -e [dbGet -p top.terms.direction output].name]
set inout_ports [dbGet -e [dbGet -p top.terms.direction inout].name]


puts "Input Ports  ([llength $in_ports])  : $in_ports"
puts "Output Ports ([llength $out_ports]) : $out_ports"
puts "Inout Ports  ([llength $inout_ports]) : $inout_ports

checkPinAssignment 

==========================================================================================================================
1_dec 
source macro_location_30_nov.tcl
setInstancePlacementStatus -allHardMacros -status placed 

addHaloToBlock {3.0 3.0 3.0 3.0} -allMacro 

setInstancePlacementStatus -allHardMacros -status fixed  

===================================================================
clearGlobalNets
globalNetConnect VDD -type pgpin -pin VDD -inst * -module {}
globalNetConnect VSS -type pgpin -pin VSS -inst * -module {}
globalNetConnect VDD -type tiehi -inst * -module {}
globalNetConnect VSS -type tielo -inst * -module {}

addRing -nets {VDD VSS} -type core_rings -follow core -layer {top Metal9 bottom Metal9 left Metal8 right Metal8} -width {top 3.0 bottom 3.0 left 3.0 right 3.0} -spacing {top 15.0 bottom 15.0 left 15.0 right 15.0} -center 1 -extend_corner {tl tr bl br lt lb rt rb}

**
**
addStripe -nets {VDD VSS} -layer M6 -direction vertical \
          -width 3.0 -spacing 6.0 -set_to_set_distance 390.0 \
          -start_from left -start_offset 5.0


to delete  " deleteAllPowerPreroutes  " it will remove all power shapes 


   setEndCapMode -leftEdge FILL2 -rightEdge FILL2 -prefix ENDCAP
deleteInst FILL*
   addEndCap -coreBoundaryOnly -prefix ENDCAP
   deleteInst ENDCAP_10041

 
deleteFiller  -prefix FILL1


 addWellTap -cell FILL2 -checkerBoard -cellInterval 100 -inrowOffset 30

#############P











