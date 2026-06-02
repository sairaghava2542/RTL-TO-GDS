# RTL-TO-GDS
     1  set TOP accel_top
     2  set TECH_NDM "/data/pdk/pdk32nm/SAED32_EDK/tech/milkyway/saed32nm_1p9m_mw.tf"
     3  set REF_NDMS "$/data/pdk/pdk32nm/SAED32_EDK/lib/stdcell_hvt/ndm/saed32hvt_c.ndm /data/pdk/pdk32nm/SAED32_EDK/lib/stdcell_lvt/ndm/saed32lvt_c.ndm /data/pdk/pdk32nm/SAED32_EDK/lib/stdcell_rvt/ndm/saed32rvt_c.ndm "
     4  create_lib ACCEL_TOP_nlib -technology $TECH_NDM -ref_libs $REF_NDMS
     5  set REF_NDMS "/data/pdk/pdk32nm/SAED32_EDK/lib/stdcell_hvt/ndm/saed32hvt_c.ndm /data/pdk/pdk32nm/SAED32_EDK/lib/stdcell_lvt/ndm/saed32lvt_c.ndm /data/pdk/pdk32nm/SAED32_EDK/lib/stdcell_rvt/ndm/saed32rvt_c.ndm "
     6  create_lib ACCEL_TOP_nlib -technology $TECH_NDM -ref_libs $REF_NDMS
     7  read_verilog ./../dc/results/accel_top.mapped.v
     8  read_sdc ./../dc/results/accel_top.mapped.sdc
     9  save_lib
    10  save_block -as design_import_done
    11  current_design $TOP
    12  link_block
    13  report_qor
    14  set mode1 "func"
    15  set corner1 "nom"
    16  set scenario1 "${mode1}::${corner1}"
    17  remove_modes -all; remove_corners -all; remove_scenarios -all
    18  create_mode $mode1
    19  create_corner $corner1
    20  create_scenario -name func::nom -mode func -corner nom
    21  current_mode func
    22  current_scenario func::nom
    23  current_corner nom
    24  current_scenario func::nom
    25  set parasitic1 "p1"
    26  set tluplus_file$parasitic1 "./../ref/tech/star_rcxt/saed32nm_1p9m_Cmax.tluplus"
    27  set layer_map_file$parasitic1
    28  set layer_map_file $parasitic1
    29  set layer_map_file $parasitic1 "./../ref/tech/star_rcxt/saed32nm_tf_itf_tluplus.map"
    30  set layer_map_file$parasitic1 "./../ref/tech/star_rcxt/saed32nm_tf_itf_tluplus.map"
    31  set parasitic2 "p2"
    32  set tluplus_file$parasitic2 "./../ref/tech/star_rcxt/saed32nm_1p9m_Cmin.tluplus"
    33  set layer_map_file$parasitic2 "./../ref/tech/star_rcxt/saed32nm_tf_itf_tluplus.map"
    34  read_parasitic_tech -tlup $tluplus_filep1 -layermap $layer_map_filep1 -name p1
    35  read_parasitic_tech -tlup $tluplus_filep2 -layermap $layer_map_filep2 -name p2
    36  set_parasitic_parameters -late_spec $parasitic1 -early_spec $parasitic2
    37  set_app_options -name place.coarse.continue_on_missing_scandef -value true
    38  his


          create_net -power {VDD}
      create_net -ground {VSS}
     ## to connect power/ground_nets
      
     connect_pg_net -all_blocks -automatic
    create_pg_ring_pattern core_ring_pattern -horizontal_layer M7 -horizontal_width 5 -horizontal_spacing 5 -vertical_layer M8 -vertical_width 5 -vertical_spacing 5
    set_pg_strategy core_power_ring -core -pattern {{name : core_ring_pattern}{nets : {VDD VSS}}{offset : {2.5 2.5}}}
    compile_pg -strategies core_power_ring
    create_pg_mesh_pattern mesh -layers { {{vertical_layer: M6}{width: 2.4} {spacing: interleaving}{pitch: 30} {offset: 10}} {{horizontal_layer: M7}{width: 2} {spacing: interleaving} {pitch: 25} {offset: 10}} {{vertical_layer: M8}{width: 2.4} {spacing: interleaving}{pitch: 30} {offset: 10}}}
    set_pg_strategy core_mesh -pattern { {pattern:mesh} {nets: VDD VSS}} -core -extension {stop: innermost_ring}
    #set_pg_strategy core_mesh -pattern { {pattern:mesh} {nets: VDD VSS}} -core -extension {{{side: 1 2} {direction: L T} {stop: innermost_ring}}}
    compile_pg -strategies core_mesh
     #######################################################
     create_pg_std_cell_conn_pattern std_cell_rail -layers {M1} -rail_width 0.06
    set_pg_strategy rail_strat -core -pattern {{name: std_cell_rail} {nets: VDD VSS} }
    compile_pg -strategies rail_strat

