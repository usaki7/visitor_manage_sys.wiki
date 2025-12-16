# safety inspection 数据表设计

3.1. users 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 用户ID |
| username | VARCHAR(255) | NOT NULL | 用户名 | 
| password_hash | VARCHAR(255) | NOT NULL | 密码哈希值 | 
| role | ENUM('inspector', 'admin') | NOT NULL | 用户角色（检查员/管理员） | 
| department_id | INT | NOT NULL, FOREIGN KEY (department_id) REFERENCES departments(id) | 所属部门ID | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

3.2. departments 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 部门ID | 
| name | VARCHAR(255) | NOT NULL | 部门名称 | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

3.3. projects 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 项目ID | 
| name | VARCHAR(255) | NOT NULL | 项目名称 | 
| description | TEXT | | 项目描述 | 
| created_by | INT | NOT NULL, FOREIGN KEY (created_by) REFERENCES users(id) | 创建者ID（管理员） | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

3.4. checklists 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 检查表ID | 
| title | VARCHAR(255) | NOT NULL | 检查表标题 | 
| description | TEXT | | 检查表描述 | 
| project_id | INT | NOT NULL, FOREIGN KEY (project_id) REFERENCES projects(id) | 所属项目ID | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

3.5. check_items 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 检查项ID | 
| checklist_id | INT | NOT NULL, FOREIGN KEY (checklist_id) REFERENCES checklists(id) | 所属检查表ID | 
| question | TEXT | NOT NULL | 检查问题 | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

3.6. inspection_records 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 检查记录ID | 
| checklist_id | INT | NOT NULL, FOREIGN KEY (checklist_id) REFERENCES checklists(id) | 所属检查表ID | 
| inspector_id | INT | NOT NULL, FOREIGN KEY (inspector_id) REFERENCES users(id) | 检查员ID | 
| project_id | INT | NOT NULL, FOREIGN KEY (project_id) REFERENCES projects(id) | 所属项目ID | 
| status | ENUM('pending', 'approved', 'rejected') | NOT NULL DEFAULT 'pending' | 审核状态（待审核/已批准/已拒绝） | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

3.7. inspection_results 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 检查结果ID | 
| inspection_record_id | INT | NOT NULL, FOREIGN KEY (inspection_record_id) REFERENCES inspection_records(id) | 所属检查记录ID | 
| check_item_id | INT | NOT NULL, FOREIGN KEY (check_item_id) REFERENCES check_items(id) | 所属检查项ID | 
| result | ENUM('pass', 'fail', 'na') | NOT NULL | 检查结果（通过/失败/不适用） | 
| notes | TEXT | | 备注 | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

