# دليل التطوير

## 🚀 بدء التطوير

### المتطلبات
- Unity 2022 LTS أو الأحدث
- Visual Studio 2019+ أو JetBrains Rider
- Git

### الخطوات الأولى

#### 1. تثبيت Unity
```bash
# استخدم Unity Hub لتثبيت النسخة المطلوبة
# https://unity.com/download
```

#### 2. استنساخ المستودع
```bash
git clone https://github.com/boussaidskander/ARElectrician-Learning.git
cd ARElectrician-Learning
```

#### 3. فتح في Unity
- افتح Unity Hub
- اختر "Add Project from disk"
- اختر مجلد المشروع

## 📚 الدروس التعليمية

### الدرس 1: الأساسيات الكهربائية

**الملف:** `Assets/Scripts/Lessons/ElectricalBasics.cs`

```csharp
public class ElectricalBasics : Lesson
{
    public override void InitializeLesson()
    {
        // تهيئة الدرس
        LoadModels();
        SetupInteractions();
    }

    public override void CompletedStep()
    {
        // تنفيذ عند إكمال خطوة
        ProgressManager.Instance.LogProgress("BasicElectrics", currentStep);
    }
}
```

### الدرس 2: الدوائر الكهربائية

**الملف:** `Assets/Scripts/Lessons/CircuitSimulation.cs`

```csharp
public class CircuitSimulation : Lesson
{
    private ElectricalComponent[] components;
    
    public void SimulateCircuit()
    {
        // محاكاة الدائرة الكهربائية
        foreach (var component in components)
        {
            component.ApplyVoltage(voltage);
            component.UpdateVisuals();
        }
    }
}
```

## 🎮 نظام AR

### ARManager.cs
```csharp
public class ARManager : MonoBehaviour
{
    public static ARManager Instance { get; private set; }
    
    public void PlaceObject(GameObject prefab, Vector3 position)
    {
        Instantiate(prefab, position, Quaternion.identity);
    }
    
    public void DetectPlanes()
    {
        // كشف الأسطح المستوية للوضع
    }
}
```

### الإجراءات المتاحة
- **Placement**: وضع الأجسام في الفضاء الحقيقي
- **Interaction**: التفاعل مع الأجسام المرسومة
- **Visualization**: عرض معلومات إضافية

## 🎨 واجهة المستخدم

### LessonUI.cs
```csharp
public class LessonUI : MonoBehaviour
{
    public void DisplayLessonContent(Lesson lesson)
    {
        titleText.text = lesson.Title;
        descriptionText.text = lesson.Description;
        UpdateProgress();
    }
    
    public void ShowHint()
    {
        // عرض تلميح
    }
}
```

## 💾 نظام الحفظ

### ProgressManager.cs
```csharp
public class ProgressManager : MonoBehaviour
{
    public void SaveProgress(string lessonId, int step)
    {
        var progress = new LessonProgress
        {
            LessonId = lessonId,
            CurrentStep = step,
            CompletedAt = DateTime.Now
        };
        
        // حفظ في PlayerPrefs أو ملف JSON
        SaveToFile(progress);
    }
    
    public LessonProgress LoadProgress(string lessonId)
    {
        return LoadFromFile(lessonId);
    }
}
```

## 🧪 الاختبار

### اختبار المشاهد محلياً
```bash
# في Unity Editor
Play > اختر المشهد > اضغط Play
```

### اختبار على الجهاز الحقيقي
```bash
# iOS
1. اختر File > Build Settings
2. اختر iOS
3. اضغط Build
4. افتح Xcode واضغط Run

# Android
1. اختر File > Build Settings
2. اختر Android
3. اضغط Build & Run
```

## 🔧 استكشاف الأخطاء

### المشاكل الشائعة

**❌ AR لا يعمل**
- تأكد من تثبيت AR Foundation
- تحقق من أذونات الكاميرا
- اختبر على جهاز مدعوم

**❌ النماذج لا تظهر**
- تحقق من مسارات الموارد
- تأكد من استيراد النماذج بشكل صحيح
- تحقق من الإضاءة

**❌ أخطاء الأداء**
- قلل عدد النماذج المعقدة
- استخدم LOD (Level of Detail)
- حسّن استخدام الذاكرة

## 📊 الأداء والتحسينات

### نصائح التحسين
1. استخدم Object Pooling للأجسام المتكررة
2. قلل دقة النسيج للأجسام البعيدة
3. استخدم Batching لتقليل Drawcalls
4. فعّل GPU Instancing

## 🚀 النشر

### بناء iOS
```bash
File > Build Settings > iOS > Build
# افتح في Xcode ثم اضغط Build & Run
```

### بناء Android
```bash
File > Build Settings > Android > Build & Run
```

### إعدادات النسخة
```csharp
// في PlayerSettings
- Company Name: Your Company
- Product Name: ARElectrician
- Version: 1.0.0
- Bundle Identifier: com.yourcompany.arelectrician
```

## 📚 المراجع المفيدة

- [Unity Documentation](https://docs.unity3d.com)
- [AR Foundation Docs](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@latest)
- [C# Documentation](https://docs.microsoft.com/en-us/dotnet/csharp/)

---

**تم آخر تحديث:** 2026-08-31
