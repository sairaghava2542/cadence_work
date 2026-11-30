# cadence_eork 

FloorPlan -site CoreSite -d 6250 5150 120 120 120 120
saveIOFile name.pin.io
loadIoFile name.pin.io

go to design browser then select only family related macros and right click go to highlight
writeFPlanScript -fileName macro_location_30_nov.tcl -sections {blocks}


legalizePin -pin * -moveFixedPin 

setPtnPinStatus -pin * -status FIXED      

setInstancePlacementStatus -allHardMacros -Status fixed  
set

