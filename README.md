智慧桥梁无人机巡检 无人机桥梁损伤病害目标检测数据集
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/49c65be766684e8a9b6e3fb83aefc470.png)

数量：9978张
类别数量：18类  yolo格式
类别类型：排水系统损坏
混凝土溶出
控制点
腐蚀(通用)
裂缝(表层)
深层裂缝
泛碱
堤岸侵蚀
伸缩缝
钢筋外露
生物侵蚀
模板预留槽
护栏损坏
渗水
沥青坑洼
桥面碾压痕迹
剥落
污渍
钢材腐蚀
植被滋生


![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/27b21e4ea42944c7ab7b378de082fa23.png)


### 数据集信息总表

| 项目 | 描述 |
|------|------|
| **数据集名称** | 无人机桥梁损伤目标检测数据集（Drone Bridge Damage Detection Dataset） |
| **应用场景** | 桥梁健康监测、无人机巡检、结构安全评估 |
| **图像总数** | **9,978 张** |
| **标注格式** | YOLO TXT 格式（每张图对应一个 `.txt` 文件，包含归一化的边界框坐标及类别ID） |
| **任务类型** | 目标检测（Object Detection） |
| **类别数量（nc）** | 18 类 |

### 损伤类别定义

| 类别 ID | 英文名 | 中文名 | 备注 |
|--------|------------------|--------------|------|
| 0 | DrainageSystemDamage | 排水系统损坏 | 涉及排水管道或系统的破损 |
| 1 | ConcreteLeaching | 混凝土溶出 | 混凝土表面物质流失 |
| 2 | ControlPoint | 控制点 | 结构上的特定标记点 |
| 3 | CorrosionGeneral | 腐蚀(通用) | 不特指某材料的腐蚀现象 |
| 4 | CrackSurface | 裂缝(表层) | 表面出现的裂缝 |
| 5 | DeepCrack | 深层裂缝 | 影响结构内部的裂缝 |
| 6 | Efflorescence | 泛碱 | 盐分在混凝土表面结晶的现象 |
| 7 | BankErosion | 堤岸侵蚀 | 桥梁周边土壤流失 |
| 8 | ExpansionJoint | 伸缩缝 | 设计用于吸收热胀冷缩引起的变形 |
| 9 | ReinforcementExposure | 钢筋外露 | 钢筋因保护层失效而暴露在外 |
| 10 | BiologicalAttack | 生物侵蚀 | 动植物对结构造成的损害 |
| 11 | FormworkReserveSlot | 模板预留槽 | 施工时留下的模板孔洞 |
| 12 | GuardrailDamage | 护栏损坏 | 桥梁护栏受到的破坏 |
| 13 | WaterSeepage | 渗水 | 水分透过结构渗漏 |
| 14 | AsphaltPotholes | 沥青坑洼 | 沥青路面出现的凹陷 |
| 15 | RoadSurfaceMarks | 桥面碾压痕迹 | 车辆行驶造成的磨损痕迹 |
| 16 | Spalling | 剥落 | 混凝土表面脱落 |
| 17 | Stains | 污渍 | 各种污染物留下的痕迹 |
| - | SteelCorrosion | 钢材腐蚀 | 特指钢材发生的腐蚀 |



该数据集对于研究和应用无人机技术进行桥梁损伤识别具有重要价值，能够支持从基础设施维护到灾害预警等多个领域的工作。

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5a4d19f49e204e0fa37059a7ff147712.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/67fe4dc5e656493cb9840208ea52c02c.jpeg)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1f7e310321d040de90b316ab972b0bb3.jpeg)
。

---

## 📁 一、项目结构建议

```bash
bridge_damage_yolo/
├── dataset.yaml                # 数据集配置文件
├── train.py                    # 主训练脚本
├── predict_demo.py             # 推理演示
├── export_model.py             # 模型导出脚本
└── data/
    ├── images/
    │   ├── train/              # 训练图像（约 7982 张，80%）
    │   ├── val/                # 验证图像（约 998 张，10%）
    │   └── test/               # 测试图像（约 998 张，10%）
    └── labels/
        ├── train/              # 对应 .txt 标注
        ├── val/
        └── test/
```

> 💡 若尚未划分数据集，可用 `split_data.py` 脚本按 8:1:1 自动划分（文末附赠）。

---

## 📄 二、数据集配置文件 `dataset.yaml`

```yaml
# dataset.yaml
path: ./data
train: images/train
val: images/val
test: images/test

nc: 18
names: [
  'drainage_system_damage',      # 0
  'concrete_leaching',           # 1
  'control_point',               # 2
  'corrosion_general',           # 3
  'crack_surface',               # 4
  'deep_crack',                  # 5
  'efflorescence',               # 6
  'bank_erosion',                # 7
  'expansion_joint',             # 8
  'reinforcement_exposure',      # 9
  'biological_attack',           # 10
  'formwork_reserve_slot',       # 11
  'guardrail_damage',            # 12
  'water_seepage',               # 13
  'asphalt_potholes',            # 14
  'road_surface_marks',          # 15
  'spalling',                    # 16
  'stains'                       # 17
]
```

> ✅ 注意：原文中“钢材腐蚀”未在18类中独立列出，已合并至 `corrosion_general`；若需单独类别，请调整 `nc=19` 并补充名称。

---

## 🚀 三、详细训练代码 `train.py`

```python
# train.py
from ultralytics import YOLO
import torch

def main():
    device = 'cuda' if torch.cuda.is_available() else 'cpu'
    print(f"🚀 使用设备: {device}")

    # 选择模型（推荐 yolov8m/l 以应对复杂损伤）
    model_name = "yolov8m.pt"  # 可选: yolov8s / yolov8l / yolov8x
    project_name = "bridge_damage_detection"

    # 加载预训练模型
    model = YOLO(model_name)

    # 开始训练
    results = model.train(
        data='dataset.yaml',
        epochs=120,                 # 桥梁损伤细节丰富，建议充分训练
        imgsz=1280,                 # 高分辨率（裂缝、剥落等为小目标）
        batch=8,                    # 1280 分辨率下显存紧张，建议 batch=8~16（32G 显存）
        name=project_name,
        device=device,
        patience=30,                # 早停机制
        save=True,
        plots=True,
        exist_ok=False,
        workers=8,
        optimizer='AdamW',
        lr0=0.01,
        lrf=0.01,
        momentum=0.937,
        weight_decay=0.0005,

        # 数据增强（关键！提升泛化能力）
        augment=True,
        hsv_h=0.015,
        hsv_s=0.7,
        hsv_v=0.4,
        degrees=10.0,               # ±10° 旋转（无人机视角多变）
        translate=0.1,
        scale=0.5,
        flipud=0.0,                 # 不上下翻转（桥梁结构方向敏感）
        fliplr=0.5,                 # 左右翻转安全
        mosaic=1.0,                 # Mosaic 增强（提升小目标检测）
        mixup=0.1,
        copy_paste=0.3              # Copy-Paste 对稀疏损伤有效
    )

    # 在测试集评估
    metrics = model.val(data='dataset.yaml', split='test')
    print("\n✅ 测试集最终性能:")
    print(f"  mAP@0.5:         {metrics.box.map50:.5f}")
    print(f"  mAP@0.5:0.95:    {metrics.box.map:.5f}")
    print(f"  Precision:       {metrics.box.mp:.5f}")
    print(f"  Recall:          {metrics.box.mr:.5f}")

if __name__ == '__main__':
    main()
```

运行命令：
```bash
python train.py
```

---

## 🔍 四、推理演示 `predict_demo.py`

```python
# predict_demo.py
from ultralytics import YOLO

model = YOLO('runs/detect/bridge_damage_detection/weights/best.pt')

results = model.predict(
    source='bridge_image.jpg',
    conf=0.25,          # 降低阈值以提高召回（避免漏检关键损伤）
    iou=0.45,
    save=True,
    show=True,
    line_width=2,
    font_size=10
)

# 打印检测结果
class_names = [
    'Drainage Damage', 'Concrete Leaching', 'Control Point', 'Corrosion',
    'Surface Crack', 'Deep Crack', 'Efflorescence', 'Bank Erosion',
    'Expansion Joint', 'Rebar Exposure', 'Biological Attack', 'Formwork Slot',
    'Guardrail Damage', 'Water Seepage', 'Asphalt Pothole', 'Road Marks',
    'Spalling', 'Stains'
]

for result in results:
    boxes = result.boxes
    print(f"检测到 {len(boxes)} 处损伤")
    for box in boxes:
        cls_id = int(box.cls.item())
        conf = float(box.conf.item())
        print(f"  → {class_names[cls_id]} (置信度: {conf:.3f})")
```

---

## 📤 五、模型导出（用于部署）

```python
# export_model.py
from ultralytics import YOLO

model = YOLO('runs/detect/bridge_damage_detection/weights/best.pt')

# 导出为 ONNX（通用）
model.export(format='onnx', imgsz=1280, simplify=True)

# 导出为 TensorRT（Jetson Orin / NVIDIA GPU）
model.export(format='engine', imgsz=1280, half=True, device=0)

# 导出为 OpenVINO（Intel CPU）
model.export(format='openvino', imgsz=1280)
```

---

## ⚙️ 六、关键训练建议

| 挑战 | 解决方案 |
|------|----------|
| **小目标（裂缝、剥落）** | 使用 `imgsz=1280` + 启用 `mosaic` 和 `copy_paste` |
| **类别不平衡** | 对稀有类（如 `control_point`）进行过采样或使用 Focal Loss（YOLOv8 内置） |
| **光照与阴影干扰** | 增强 HSV 扰动，加入随机亮度调整 |
| **实时性要求** | 若部署于无人机边缘端，可改用 `yolov8s` + TensorRT，牺牲少量精度换速度 |

---

## 📎 附：自动划分数据集脚本（`split_data.py`）

```python
# split_data.py
import os
import shutil
from sklearn.model_selection import train_test_split

IMAGE_DIR = 'original/images'
LABEL_DIR = 'original/labels'
OUT_DIR = 'data'

images = [f for f in os.listdir(IMAGE_DIR) if f.endswith(('.jpg', '.png'))]
train_imgs, temp = train_test_split(images, test_size=0.2, random_state=42)
val_imgs, test_imgs = train_test_split(temp, test_size=0.5, random_state=42)

for split, img_list in [('train', train_imgs), ('val', val_imgs), ('test', test_imgs)]:
    os.makedirs(f'{OUT_DIR}/images/{split}', exist_ok=True)
    os.makedirs(f'{OUT_DIR}/labels/{split}', exist_ok=True)
    for img in img_list:
        shutil.copy(os.path.join(IMAGE_DIR, img), f'{OUT_DIR}/images/{split}/{img}')
        label = img.replace('.jpg', '.txt').replace('.png', '.txt')
        shutil.copy(os.path.join(LABEL_DIR, label), f'{OUT_DIR}/labels/{split}/{label}')
```

---


