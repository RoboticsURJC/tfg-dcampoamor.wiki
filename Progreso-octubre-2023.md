![Progreso junio 2023](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/portadas/Portada%20Octubre%202023.png)

__[SEMANA 26 (16/10/2023-22/10/2023)](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-octubre-2023#semana-26-16102023-22102023)__
* [Pruebas de código y programa para enviar a un robot UR a una posición determinada por un sistema de visión externo](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-octubre-2023#pruebas-de-c%C3%B3digo-y-programa-para-enviar-a-un-robot-ur-a-una-posici%C3%B3n-determinada-por-un-sistema-de-visi%C3%B3n-externo)

* [Elabración de la memoria](https://github.com/RoboticsURJC/tfg-dcampoamor/wiki/Progreso-octubre-2023#elaboraci%C3%B3n-de-la-memoria)


## Semana 26 (16/10/2023-22/10/2023)
* ### Pruebas de código y programa para enviar a un robot UR a una posición determinada por un sistema de visión externo

  Se realizaron las primeras pruebas para poder enviar a un brazo robótico de la marca Universal Robots y modelo UR5e a una posición en el espacio determinada por un sistema de visión externo.

  Para ello se elaboró el programa de robot [visionsimple.urp](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/visionsimple.urp).

  ![visionsimple program](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/visionsimple.jpeg)

  Este programa puede leerse también como [script](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/src/robot/visionsimple.script) de la siguiente manera: 

  ```
  def visionsimple():
    set_tool_communication(False, 115200, 0, 1, 1.5, 3.5)
    set_tool_output_mode(0)
    set_tool_digital_output_mode(0, 1)
    set_tool_digital_output_mode(1, 1)
    set_tool_voltage(0)
    set_gravity([0.0, 0.0, 9.82])
    set_standard_analog_input_domain(0, 1)
    set_standard_analog_input_domain(1, 1)
    set_tool_analog_input_domain(0, 1)
    set_tool_analog_input_domain(1, 1)
    set_analog_outputdomain(0, 0)
    set_analog_outputdomain(1, 0)
    set_input_actions_to_default()
    set_target_payload(0.000000, [0.000000, 0.000000, 0.000000], [0.000000, 0.000000, 0.000000, 0.000000, 0.000000, 0.000000])
    set_tcp(p[0.0,0.0,0.0,0.0,0.0,0.0])
    step_count_8bc87aee_d807_40ef_b872_d7b5435bde05 = 0.0
    thread Step_Counter_Thread_1e9a2406_c633_419c_b6e2_0c27312ef4da():
      while (True):
        step_count_8bc87aee_d807_40ef_b872_d7b5435bde05 = step_count_8bc87aee_d807_40ef_b872_d7b5435bde05 + 1.0
        sync()
      end
    end
    run Step_Counter_Thread_1e9a2406_c633_419c_b6e2_0c27312ef4da()
    set_safety_mode_transition_hardness(1)
    global punto_ref_p=p[-.115755230449, -.608104231571, .633047341516, -.028750562618, 2.224872447434, -2.143508715282]
    global punto_ref_q=[-1.5460882244741576, -1.835829803453966, -1.3966552787100062, 0.05425187699994984, 1.596467105108804, 
    0.02361196008044309]
    while (True):
      $ 1 "Robot Program"
      $ 2 "MoveJ"
      $ 3 "punto_ref" "breakAfter"
      movej(get_inverse_kin(pose_trans(punto_ref_p, get_tcp_offset()), qnear=punto_ref_q), a=1.3962634015954636, v=1.0471975511965976)
      $ 4 "Datos_Recibidos_Camara"
      $ 5 "'Esperar la foto realizada por la camara'"
      # 'Esperar la foto realizada por la camara'
      $ 6 "x≔400"
      global x=400
      $ 7 "y≔200"
      global y=200
      $ 8 "rz≔30"
      global rz=30
      $ 9 "Calcular_Posicion_Pick"
      $ 10 "'# Convertir mm a m y grados a rad'"
      # '# Convertir mm a m y grados a rad'
      $ 11 "pos_base_camara≔p[(x/1000), (y/1000), 0, 0, 0, d2r(rz)]"
      global pos_base_camara=p[(x/1000), (y/1000), 0, 0, 0, d2r(rz)]
      $ 12 "pos_pick≔pose_trans(punto_ref, pos_base_camara)"
      global pos_pick=pose_trans(pose_trans(punto_ref_p, get_tcp_offset()), pos_base_camara)
      $ 13 "Mover_a_pos_pick"
      $ 14 "MoveL"
      $ 15 "pos_pick" "breakAfter"
      movel(pos_pick, a=1.2, v=0.25)
    end
  end
  ```

  Siendo la posición x=200, y=400, rz=30 la posición devuelta por el sistema de visión en su eje de coordenadas.
  
  ![posetrans()](https://github.com/RoboticsURJC/tfg-dcampoamor/blob/main/img/code/UR/pose_trans().png)

  Este lenguaje de script de UR es el lenguaje de alto nivel desarrollado por la propia compañía, y basado en el lenguaje de script de Python, y es una alternativa a la realización de una estructura programada en la IGU (Interfaz Gŕafica de Usuario) Polyscope.

* ### Elaboración de la memoria

  De manera paralela a la consecución de pruebas, se inició la elaboración de la [memoria](https://github.com/dcampoamor/tfg-dcampoamor/tree/dcampoamor_main/memoria) del trabajo. 