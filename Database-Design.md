# safety inspection 数据表设计

3.1. users 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 用户ID |
| username | VARCHAR(255) | NOT NULL | 用户名 | 
| password_hash | VARCHAR(255) | NOT NULL | 密码哈希值 | 
| role | ENUM('inspector', 'admin') | NOT NULL | 用户角色（检查员/管理员） | 
| department_id | INT | NOT NULL, FOREIGN KEY (department_id) REFERENCES departments(id) | 所属部门ID | 
| is_active | BOOLEAN | DEFAULT FALSE | 账户状态 (0:待审核, 1:正式成员) | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 

3.2. departments 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 部门ID | 
| name | VARCHAR(255) | NOT NULL | 部门名称 | 

3.3. projects 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 项目ID | 
| name | VARCHAR(255) | NOT NULL | 项目名称 | 
| date | DATE | NOT NULL | 检查日期 | 
| status | ENUM('pending', 'approved', 'rejected') | NOT NULL DEFAULT 'pending' | 审核状态（待审核/已批准/已拒绝） | 
| inspector_id | INT | FOREIGN KEY REFERENCES users(id) | 为空表示待填写 | 
| created_by | INT | NOT NULL, FOREIGN KEY (created_by) REFERENCES users(id) | 创建者ID（管理员） | 
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 

3.5. check_items 表

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 检查项ID | 
| content | VARCHAR(500) | NOT NULL | 检查问题 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 

project_items 表 (关联/结果表)

| 字段名 | 数据类型 | 约束 | 描述 | 
| :--- | :--- | :--- | :--- | 
| id | INT | PRIMARY KEY AUTO_INCREMENT | 检查项ID | 
| project_id | VARCHAR(500) | NOT NULL | 检查问题 |
| check_item_id | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 | 
| result | ENUM('yes', 'no', 'na') | NULLABLE | 检查结果 (Yes/No/NA) |
| note | TEXT | NULL | 备注 |
| image | VARCHAR | NULL | 图片路径 |


