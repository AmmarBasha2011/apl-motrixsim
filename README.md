Last updated: 2026-12-22

# مكتبة motrixsim للغة APL

مكتبة motrixsim للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `motrixsim`.

## التثبيت

```
عمار مكتبة تحميل motrixsim
```

أو من داخل مشروعك:

```apl
استورد motrixsim
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `motrixsim`، فلازم تكون متسطبة:

```
pip install motrixsim-core
```

## الكلمات اللي بتضيفها

**216 عنصراً عربياً** (الدوال: 213، الثوابت: 3).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `باي_موجة_ثالثة_H_فيلد` | `motrixsim.HField` | دالة |
| `باي_موجة_ثالثة_H_فيلد_جلب` | `motrixsim.HField.get` | دالة |
| `باي_موجة_ثالثة_أساس_سينسور` | `motrixsim.BaseSensor` | دالة |
| `باي_موجة_ثالثة_ادهيسيون_اكتواتور` | `motrixsim.AdhesionActuator` | دالة |
| `باي_موجة_ثالثة_اكتواتور` | `motrixsim.Actuator` | دالة |
| `باي_موجة_ثالثة_اكتواتور_جلب_كترل` | `motrixsim.Actuator.get_ctrl` | دالة |
| `باي_موجة_ثالثة_اكتواتور_سينسور` | `motrixsim.ActuatorSensor` | دالة |
| `باي_موجة_ثالثة_اكتواتور_ضبط_كترل` | `motrixsim.Actuator.set_ctrl` | دالة |
| `باي_موجة_ثالثة_اكتواتور_وفيريد_خطأ` | `motrixsim.ActuatorOverrideError` | دالة |
| `باي_موجة_ثالثة_اكتواتور_وفيريد_ونسوبورتيد_نوع_خطأ` | `motrixsim.ActuatorOverrideUnsupportedTypeError` | دالة |
| `باي_موجة_ثالثة_اكتواتور_وفيريد_ينفاليد_قيمة_خطأ` | `motrixsim.ActuatorOverrideInvalidValueError` | دالة |
| `باي_موجة_ثالثة_اكد_كلي_اكد` | `motrixsim.acd_cli.acd` | دالة |
| `باي_موجة_ثالثة_اكد_كلي_مين` | `motrixsim.acd_cli.main` | دالة |
| `باي_موجة_ثالثة_بودي` | `motrixsim.Body` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_بوس` | `motrixsim.Body.get_pose` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_بوسيتيون` | `motrixsim.Body.get_position` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_جوينت` | `motrixsim.Body.get_joint` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_جوينت_دوف_بوس` | `motrixsim.Body.get_joint_dof_pos` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_جوينت_دوف_فيل` | `motrixsim.Body.get_joint_dof_vel` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_جيوم` | `motrixsim.Body.get_geom` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_دوف_بوس_ينديسيس` | `motrixsim.Body.get_dof_pos_indices` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_دوف_فيل_ينديسيس` | `motrixsim.Body.get_dof_vel_indices` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_روتاتيون` | `motrixsim.Body.get_rotation` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_روتاتيون_مات` | `motrixsim.Body.get_rotation_mat` | دالة |
| `باي_موجة_ثالثة_بودي_جلب_لينك` | `motrixsim.Body.get_link` | دالة |
| `باي_موجة_ثالثة_بودي_دوف_بوس_مدى` | `motrixsim.Body.dof_pos_range` | دالة |
| `باي_موجة_ثالثة_بودي_دوف_فيل_مدى` | `motrixsim.Body.dof_vel_range` | دالة |
| `باي_موجة_ثالثة_بودي_ضبط_اكتواتور_كترلس` | `motrixsim.Body.set_actuator_ctrls` | دالة |
| `باي_موجة_ثالثة_بودي_ضبط_دوف_بوس` | `motrixsim.Body.set_dof_pos` | دالة |
| `باي_موجة_ثالثة_بودي_ضبط_دوف_فيل` | `motrixsim.Body.set_dof_vel` | دالة |
| `باي_موجة_ثالثة_بوسيتيون_اكتواتور` | `motrixsim.PositionActuator` | دالة |
| `باي_موجة_ثالثة_بوسيتيون_اكتواتور_جلب_كب_وفيريد` | `motrixsim.PositionActuator.get_kp_override` | دالة |
| `باي_موجة_ثالثة_بوسيتيون_اكتواتور_جلب_كد_وفيريد` | `motrixsim.PositionActuator.get_kd_override` | دالة |
| `باي_موجة_ثالثة_بوسيتيون_اكتواتور_ضبط_دامبينج_وفيريد` | `motrixsim.PositionActuator.set_damping_override` | دالة |
| `باي_موجة_ثالثة_بوسيتيون_اكتواتور_ضبط_كب_وفيريد` | `motrixsim.PositionActuator.set_kp_override` | دالة |
| `باي_موجة_ثالثة_تاوتش_سينسور` | `motrixsim.TouchSensor` | دالة |
| `باي_موجة_ثالثة_تيرين_سكانير` | `motrixsim.TerrainScanner` | دالة |
| `باي_موجة_ثالثة_تيرين_سكانير_سكان` | `motrixsim.TerrainScanner.scan` | دالة |
| `باي_موجة_ثالثة_جوينت` | `motrixsim.Joint` | دالة |
| `باي_موجة_ثالثة_جوينت_جلب_ارماتور_وفيريد` | `motrixsim.Joint.get_armature_override` | دالة |
| `باي_موجة_ثالثة_جوينت_جلب_دوف_بوس` | `motrixsim.Joint.get_dof_pos` | دالة |
| `باي_موجة_ثالثة_جوينت_جلب_دوف_فيل` | `motrixsim.Joint.get_dof_vel` | دالة |
| `باي_موجة_ثالثة_جوينت_جلب_فريكتيونلوس_وفيريد` | `motrixsim.Joint.get_frictionloss_override` | دالة |
| `باي_موجة_ثالثة_جوينت_سينسور` | `motrixsim.JointSensor` | دالة |
| `باي_موجة_ثالثة_جوينت_ضبط_ارماتور_وفيريد` | `motrixsim.Joint.set_armature_override` | دالة |
| `باي_موجة_ثالثة_جوينت_ضبط_دوف_بوس` | `motrixsim.Joint.set_dof_pos` | دالة |
| `باي_موجة_ثالثة_جوينت_ضبط_دوف_فيل` | `motrixsim.Joint.set_dof_vel` | دالة |
| `باي_موجة_ثالثة_جوينت_ضبط_فريكتيونلوس_وفيريد` | `motrixsim.Joint.set_frictionloss_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور` | `motrixsim.GeneralActuator` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_جلب_انحياز_وفيريد` | `motrixsim.GeneralActuator.get_bias_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_جلب_جين_وفيريد` | `motrixsim.GeneralActuator.get_gain_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_جلب_دامبينج_وفيريد` | `motrixsim.GeneralActuator.get_damping_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_جلب_ستيفنيس_وفيريد` | `motrixsim.GeneralActuator.get_stiffness_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_ضبط_انحياز_وفيريد` | `motrixsim.GeneralActuator.set_bias_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_ضبط_جين_وفيريد` | `motrixsim.GeneralActuator.set_gain_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_ضبط_دامبينج_وفيريد` | `motrixsim.GeneralActuator.set_damping_override` | دالة |
| `باي_موجة_ثالثة_جينيرال_اكتواتور_ضبط_ستيفنيس_وفيريد` | `motrixsim.GeneralActuator.set_stiffness_override` | دالة |
| `باي_موجة_ثالثة_جيوم` | `motrixsim.Geom` | دالة |
| `باي_موجة_ثالثة_جيوم_H_فيلد` | `motrixsim.GeomHField` | دالة |
| `باي_موجة_ثالثة_جيوم_H_فيلد_عينة_هيغت` | `motrixsim.GeomHField.sample_height` | دالة |
| `باي_موجة_ثالثة_جيوم_بلان` | `motrixsim.GeomPlane` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_اكتيف_وفيريد` | `motrixsim.Geom.get_active_override` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_انجولار_فيلوسيتي` | `motrixsim.Geom.get_angular_velocity` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_بوس` | `motrixsim.Geom.get_pose` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_بوس_وفيريد` | `motrixsim.Geom.get_pos_override` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_شاب_وفيريد` | `motrixsim.Geom.get_shape_override` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_فريكتيون_وفيريد` | `motrixsim.Geom.get_friction_override` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_كوات_وفيريد` | `motrixsim.Geom.get_quat_override` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_لوكال_اب` | `motrixsim.Geom.get_local_aabb` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_لينير_فيلوسيتي` | `motrixsim.Geom.get_linear_velocity` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_ميش_فاريانت_وفيريد` | `motrixsim.Geom.get_mesh_variant_override` | دالة |
| `باي_موجة_ثالثة_جيوم_جلب_ورلد_اب` | `motrixsim.Geom.get_world_aabb` | دالة |
| `باي_موجة_ثالثة_جيوم_سفير` | `motrixsim.GeomSphere` | دالة |
| `باي_موجة_ثالثة_جيوم_سفير_جلب_حجم_وفيريد` | `motrixsim.GeomSphere.get_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_سفير_ضبط_حجم_وفيريد` | `motrixsim.GeomSphere.set_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_سيليندير` | `motrixsim.GeomCylinder` | دالة |
| `باي_موجة_ثالثة_جيوم_سيليندير_جلب_حجم_وفيريد` | `motrixsim.GeomCylinder.get_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_سيليندير_ضبط_حجم_وفيريد` | `motrixsim.GeomCylinder.set_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_ضبط_اكتيف_وفيريد` | `motrixsim.Geom.set_active_override` | دالة |
| `باي_موجة_ثالثة_جيوم_ضبط_بوس_وفيريد` | `motrixsim.Geom.set_pose_override` | دالة |
| `باي_موجة_ثالثة_جيوم_ضبط_شاب_وفيريد` | `motrixsim.Geom.set_shape_override` | دالة |
| `باي_موجة_ثالثة_جيوم_ضبط_فريكتيون_وفيريد` | `motrixsim.Geom.set_friction_override` | دالة |
| `باي_موجة_ثالثة_جيوم_كابسول` | `motrixsim.GeomCapsule` | دالة |
| `باي_موجة_ثالثة_جيوم_كابسول_جلب_حجم_وفيريد` | `motrixsim.GeomCapsule.get_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_كابسول_ضبط_حجم_وفيريد` | `motrixsim.GeomCapsule.set_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_كوبويد` | `motrixsim.GeomCuboid` | دالة |
| `باي_موجة_ثالثة_جيوم_كوبويد_جلب_حجم_وفيريد` | `motrixsim.GeomCuboid.get_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_كوبويد_ضبط_حجم_وفيريد` | `motrixsim.GeomCuboid.set_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_ميش` | `motrixsim.GeomMesh` | دالة |
| `باي_موجة_ثالثة_جيوم_يليبسويد` | `motrixsim.GeomEllipsoid` | دالة |
| `باي_موجة_ثالثة_جيوم_يليبسويد_جلب_حجم_وفيريد` | `motrixsim.GeomEllipsoid.get_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_يليبسويد_ضبط_حجم_وفيريد` | `motrixsim.GeomEllipsoid.set_size_override` | دالة |
| `باي_موجة_ثالثة_جيوم_ينفينيت_بلان` | `motrixsim.GeomInfinitePlane` | دالة |
| `باي_موجة_ثالثة_حمّل_موديل` | `motrixsim.load_model` | دالة |
| `باي_موجة_ثالثة_خيارات` | `motrixsim.Options` | دالة |
| `باي_موجة_ثالثة_ديسجوينت_ينديسيس` | `motrixsim.DisjointIndices` | دالة |
| `باي_موجة_ثالثة_ريبورت_أعلام` | `motrixsim.ReportFlags` | دالة |
| `باي_موجة_ثالثة_ريكاست_كاميرا_ريتورنس` | `motrixsim.RaycastCameraReturns` | دالة |
| `باي_موجة_ثالثة_ريكاست_كاميرا_سينسور` | `motrixsim.RaycastCameraSensor` | دالة |
| `باي_موجة_ثالثة_سوبتري_سينسور` | `motrixsim.SubtreeSensor` | دالة |
| `باي_موجة_ثالثة_سيت` | `motrixsim.Site` | دالة |
| `باي_موجة_ثالثة_سيت_جلب_بوس` | `motrixsim.Site.get_pose` | دالة |
| `باي_موجة_ثالثة_سيت_جلب_بوسيتيون` | `motrixsim.Site.get_position` | دالة |
| `باي_موجة_ثالثة_سيت_جلب_جاكوبيان` | `motrixsim.Site.get_jacobian` | دالة |
| `باي_موجة_ثالثة_سيت_جلب_روتاتيون_مات` | `motrixsim.Site.get_rotation_mat` | دالة |
| `باي_موجة_ثالثة_سيت_سينسور` | `motrixsim.SiteSensor` | دالة |
| `باي_موجة_ثالثة_سيت_شاب` | `motrixsim.SiteShape` | دالة |
| `باي_موجة_ثالثة_سين_بيانات` | `motrixsim.SceneData` | دالة |
| `باي_موجة_ثالثة_سين_بيانات_جلب` | `motrixsim.SceneData.get` | دالة |
| `باي_موجة_ثالثة_سين_بيانات_ريسيت` | `motrixsim.SceneData.reset` | دالة |
| `باي_موجة_ثالثة_سين_بيانات_ضبط_دوف_بوس` | `motrixsim.SceneData.set_dof_pos` | دالة |
| `باي_موجة_ثالثة_سين_بيانات_ضبط_دوف_فيل` | `motrixsim.SceneData.set_dof_vel` | دالة |
| `باي_موجة_ثالثة_سين_موديل` | `motrixsim.SceneModel` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_اكتواتور` | `motrixsim.SceneModel.get_actuator` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_اكتواتور_فهرس` | `motrixsim.SceneModel.get_actuator_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_اكتواتور_كترلس` | `motrixsim.SceneModel.get_actuator_ctrls` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_بودي` | `motrixsim.SceneModel.get_body` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_بودي_فهرس` | `motrixsim.SceneModel.get_body_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_جرافيتي_وفيريد` | `motrixsim.SceneModel.get_gravity_override` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_جوينت` | `motrixsim.SceneModel.get_joint` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_جوينت_فهرس` | `motrixsim.SceneModel.get_joint_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_جيوم` | `motrixsim.SceneModel.get_geom` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_جيوم_فهرس` | `motrixsim.SceneModel.get_geom_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_سيت` | `motrixsim.SceneModel.get_site` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_سيت_فهرس` | `motrixsim.SceneModel.get_site_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_سينسور_قيم` | `motrixsim.SceneModel.get_sensor_values` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_سينسور_قيمة` | `motrixsim.SceneModel.get_sensor_value` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_كاميرا_بوسيس` | `motrixsim.SceneModel.get_camera_poses` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_كونتاكت_كويري` | `motrixsim.SceneModel.get_contact_query` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_ليدار_ستاتوس` | `motrixsim.SceneModel.get_lidar_status` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك` | `motrixsim.SceneModel.get_link` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_انجولار_فيلوسيتيس` | `motrixsim.SceneModel.get_link_angular_velocities` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_بوسيس` | `motrixsim.SceneModel.get_link_poses` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_روتاتيون_ماتس` | `motrixsim.SceneModel.get_link_rotation_mats` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_ستاتيس` | `motrixsim.SceneModel.get_link_states` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_فهرس` | `motrixsim.SceneModel.get_link_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_فيلوسيتيس` | `motrixsim.SceneModel.get_link_velocities` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_لينير_فيلوسيتيس` | `motrixsim.SceneModel.get_link_linear_velocities` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_لينك_نيت_كونتاكت_فورسيس` | `motrixsim.SceneModel.get_link_net_contact_forces` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_هفيلد` | `motrixsim.SceneModel.get_hfield` | دالة |
| `باي_موجة_ثالثة_سين_موديل_جلب_هفيلد_فهرس` | `motrixsim.SceneModel.get_hfield_index` | دالة |
| `باي_موجة_ثالثة_سين_موديل_ريكاست_كلوسيست` | `motrixsim.SceneModel.raycast_closest` | دالة |
| `باي_موجة_ثالثة_سين_موديل_ستيب` | `motrixsim.SceneModel.step` | دالة |
| `باي_موجة_ثالثة_سين_موديل_ستيب_ن` | `motrixsim.SceneModel.step_n` | دالة |
| `باي_موجة_ثالثة_سين_موديل_ضبط_جرافيتي_وفيريد` | `motrixsim.SceneModel.set_gravity_override` | دالة |
| `باي_موجة_ثالثة_سين_موديل_فوروارد_كينيماتيك` | `motrixsim.SceneModel.forward_kinematic` | دالة |
| `باي_موجة_ثالثة_سين_موديل_كومبوت_ينيت_دوف_بوس` | `motrixsim.SceneModel.compute_init_dof_pos` | دالة |
| `باي_موجة_ثالثة_سين_موديل_كومبيل_اكتب` | `motrixsim.SceneModel.compile_write` | دالة |
| `باي_موجة_ثالثة_سين_موديل_كومبيل_كويري` | `motrixsim.SceneModel.compile_query` | دالة |
| `باي_موجة_ثالثة_سينسور_كوليكتيون` | `motrixsim.SensorCollection` | دالة |
| `باي_موجة_ثالثة_شاب` | `motrixsim.Shape` | دالة |
| `باي_موجة_ثالثة_شاب_أنواع` | `motrixsim.Shape.types` | دالة |
| `باي_موجة_ثالثة_شاب_نوع_ناميس` | `motrixsim.Shape.type_names` | دالة |
| `باي_موجة_ثالثة_شغّل_ريندير_لوب` | `motrixsim.run.render_loop` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس` | `motrixsim.FloatingBase` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_ترجمة` | `motrixsim.FloatingBase.get_translation` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_جلوبال_انجولار_فيلوسيتي` | `motrixsim.FloatingBase.get_global_angular_velocity` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_جلوبال_لينير_فيلوسيتي` | `motrixsim.FloatingBase.get_global_linear_velocity` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_دوف_بوس` | `motrixsim.FloatingBase.get_dof_pos` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_دوف_فيل` | `motrixsim.FloatingBase.get_dof_vel` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_روتاتيون` | `motrixsim.FloatingBase.get_rotation` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_جلب_لوكال_انجولار_فيلوسيتي` | `motrixsim.FloatingBase.get_local_angular_velocity` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_ضبط_ترجمة` | `motrixsim.FloatingBase.set_translation` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_ضبط_جلوبال_انجولار_فيلوسيتي` | `motrixsim.FloatingBase.set_global_angular_velocity` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_ضبط_جلوبال_لينير_فيلوسيتي` | `motrixsim.FloatingBase.set_global_linear_velocity` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_ضبط_روتاتيون` | `motrixsim.FloatingBase.set_rotation` | دالة |
| `باي_موجة_ثالثة_فلوتينج_أساس_ضبط_لوكال_انجولار_فيلوسيتي` | `motrixsim.FloatingBase.set_local_angular_velocity` | دالة |
| `باي_موجة_ثالثة_فيلوسيتي_اكتواتور` | `motrixsim.VelocityActuator` | دالة |
| `باي_موجة_ثالثة_فيلوسيتي_اكتواتور_جلب_كف_وفيريد` | `motrixsim.VelocityActuator.get_kv_override` | دالة |
| `باي_موجة_ثالثة_فيلوسيتي_اكتواتور_ضبط_كف_وفيريد` | `motrixsim.VelocityActuator.set_kv_override` | دالة |
| `باي_موجة_ثالثة_كاميرا` | `motrixsim.Camera` | دالة |
| `باي_موجة_ثالثة_كاميرا_جلب_بوس` | `motrixsim.Camera.get_pose` | دالة |
| `باي_موجة_ثالثة_كاميرا_مجر` | `motrixsim.CameraMgr` | دالة |
| `باي_موجة_ثالثة_كاميرا_مجر_توليست` | `motrixsim.CameraMgr.tolist` | دالة |
| `باي_موجة_ثالثة_كاميرا_مجر_جلب_فهرس` | `motrixsim.CameraMgr.get_index` | دالة |
| `باي_موجة_ثالثة_كونتاكت_سينسور` | `motrixsim.ContactSensor` | دالة |
| `باي_موجة_ثالثة_كونتاكت_كويري` | `motrixsim.ContactQuery` | دالة |
| `باي_موجة_ثالثة_كونتاكت_كويري_كونتاكتينج_جيومس` | `motrixsim.ContactQuery.contacting_geoms` | دالة |
| `باي_موجة_ثالثة_كونتاكت_كويري_هل_كوليدينج` | `motrixsim.ContactQuery.is_colliding` | دالة |
| `باي_موجة_ثالثة_كيفرام` | `motrixsim.Keyframe` | دالة |
| `باي_موجة_ثالثة_كيفرام_ابلي` | `motrixsim.Keyframe.apply` | دالة |
| `باي_موجة_ثالثة_ليدار_ريتورنس` | `motrixsim.LidarReturns` | دالة |
| `باي_موجة_ثالثة_ليدار_سكان_ستاتوس` | `motrixsim.LidarScanStatus` | دالة |
| `باي_موجة_ثالثة_ليدار_سينسور` | `motrixsim.LidarSensor` | دالة |
| `باي_موجة_ثالثة_ليسينس_مين` | `motrixsim.license.main` | دالة |
| `باي_موجة_ثالثة_لينك` | `motrixsim.Link` | دالة |
| `باي_موجة_ثالثة_لينك_أضف_يكستيرنال_توركوي` | `motrixsim.Link.add_external_torque` | دالة |
| `باي_موجة_ثالثة_لينك_أضف_يكستيرنال_فورك` | `motrixsim.Link.add_external_force` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_انجولار_فيلوسيتي` | `motrixsim.Link.get_angular_velocity` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_بوس` | `motrixsim.Link.get_pose` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_بوسيتيون` | `motrixsim.Link.get_position` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_جوينت` | `motrixsim.Link.get_joint` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_روتاتيون` | `motrixsim.Link.get_rotation` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_روتاتيون_مات` | `motrixsim.Link.get_rotation_mat` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_سينتير_من_ماس_وفيريد` | `motrixsim.Link.get_center_of_mass_override` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_لينير_فيلوسيتي` | `motrixsim.Link.get_linear_velocity` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_ماس_وفيريد` | `motrixsim.Link.get_mass_override` | دالة |
| `باي_موجة_ثالثة_لينك_جلب_ينيرتيا_وفيريد` | `motrixsim.Link.get_inertia_override` | دالة |
| `باي_موجة_ثالثة_لينك_جوينتس` | `motrixsim.Link.joints` | دالة |
| `باي_موجة_ثالثة_لينك_ضبط_برينسيبال_ينيرتيا_وفيريد` | `motrixsim.Link.set_principal_inertia_override` | دالة |
| `باي_موجة_ثالثة_لينك_ضبط_سينتير_من_ماس_وفيريد` | `motrixsim.Link.set_center_of_mass_override` | دالة |
| `باي_موجة_ثالثة_لينك_ضبط_ماس_وفيريد` | `motrixsim.Link.set_mass_override` | دالة |
| `باي_موجة_ثالثة_لينك_ضبط_ينيرتيا_وفيريد` | `motrixsim.Link.set_inertia_override` | دالة |
| `باي_موجة_ثالثة_موتريكسيم_حمّل_مجكف_نص` | `motrixsim.motrixsim.load_mjcf_str` | دالة |
| `باي_موجة_ثالثة_موتريكسيم_ريل_دتيب` | `motrixsim.motrixsim.real_dtype` | دالة |
| `باي_موجة_ثالثة_موتريكسيم_ستيب` | `motrixsim.motrixsim.step` | دالة |
| `باي_موجة_ثالثة_موتريكسيم_فوروارد_كينيماتيك` | `motrixsim.motrixsim.forward_kinematic` | دالة |
| `باي_موجة_ثالثة_موتريكسيم_ينيت_ثريد_بول` | `motrixsim.motrixsim.init_thread_pool` | دالة |
| `باي_موجة_ثالثة_موتور_اكتواتور` | `motrixsim.MotorActuator` | دالة |
| `باي_موجة_ثالثة_موكاب` | `motrixsim.Mocap` | دالة |
| `باي_موجة_ثالثة_موكاب_ضبط_بوس` | `motrixsim.Mocap.set_pose` | دالة |
| `باي_موجة_ثالثة_يبل_باكير_باك_طبّق` | `motrixsim.ibl_baker.bake_map` | دالة |
| `باي_موجة_ثالثة_ينتيراكتيف_فيوير_شغّل` | `motrixsim.interactive_viewer.run` | دالة |
| `باي_موجة_ثالثة_اكد_كلي_افتراضي_MAX_كونفيكس_HULL` | `motrixsim.acd_cli.DEFAULT_MAX_CONVEX_HULL` | ثابت |
| `باي_موجة_ثالثة_اكد_كلي_افتراضي_اوتبوت` | `motrixsim.acd_cli.DEFAULT_OUTPUT` | ثابت |
| `باي_موجة_ثالثة_اكد_كلي_افتراضي_ثريشولد` | `motrixsim.acd_cli.DEFAULT_THRESHOLD` | ثابت |
