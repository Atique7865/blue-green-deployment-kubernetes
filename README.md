# 🚀 Kubernetes Blue-Green Deployment Example

এই README ফাইলে একটা সহজ **Blue-Green Deployment** উদাহরণ ও Visualization দেখানো হয়েছে যাতে সহজে বুঝে ফেলা যায় এই প্যাটার্ন কিভাবে কাজ করে।

---

## 🧩 ধরো তোমার অ্যাপের নাম `myapp`

তুমি এখন দুইটা আলাদা Deployment ব্যবহার করবে:

- `myapp-blue` (পুরনো version)
- `myapp-green` (নতুন version)

এবং একটা Service — `myapp-service`, যা ট্রাফিক পাঠাবে শুধু একটার দিকে (label selector দিয়ে)।

---

## 📄 myapp-blue.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-blue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
        - name: myapp
          image: myapp:v1
          ports:
            - containerPort: 8080
```

---

## 📄 myapp-green.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-green
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
        - name: myapp
          image: myapp:v2
          ports:
            - containerPort: 8080
```

---

## 📄 myapp-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: LoadBalancer
  selector:
    app: myapp
    version: blue   # প্রথমে blue version-এর দিকে ট্রাফিক পাঠাচ্ছে
  ports:
    - port: 80
      targetPort: 8080
```

---

## ⚙️ ডিপ্লয়মেন্ট ধাপ

1️⃣ প্রথমে `blue` deployment apply করো

```bash
kubectl apply -f myapp-blue.yaml
kubectl apply -f myapp-service.yaml
```

2️⃣ এখন `green` deployment apply করো

```bash
kubectl apply -f myapp-green.yaml
```

3️⃣ নতুন `green` version টেস্ট করো (service বা port-forward দিয়ে)।

4️⃣ যদি সব ঠিক থাকে, service selector পরিবর্তন করো👇

```bash
kubectl patch service myapp-service -p '{"spec":{"selector":{"app":"myapp","version":"green"}}}'
```

এখন সব ট্রাফিক চলে যাবে `green` pods-এ।

5️⃣ যদি কোনো সমস্যা হয়, rollback খুব সহজ👇

```bash
kubectl patch service myapp-service -p '{"spec":{"selector":{"app":"myapp","version":"blue"}}}'
```

---

## 🧠 Visualization Diagram

```
        ┌────────────────────┐
        │  Users / Clients   │
        └────────┬───────────┘
                 │
          ┌──────▼──────┐
          │ myapp-service│
          │ selector: blue│
          └──────┬───────┘
       ┌─────────┴─────────┐
       │                   │
 ┌─────▼─────┐       ┌─────▼─────┐
 │ myapp-blue│       │myapp-green│
 │ image:v1  │       │ image:v2  │
 └───────────┘       └───────────┘
```

✅ প্রথমে সার্ভিস `blue`-এর দিকে ট্রাফিক পাঠায়।  
✅ সব ঠিক হলে selector পরিবর্তন করে `green`-এ পাঠাও।  
✅ সমস্যা হলে আবার `blue`-তে ফিরে যাও।

---

## 📊 Rolling Update vs Blue-Green Deployment

| বিষয়                        | Rolling Update 🌀                        | Blue-Green Deployment 🟩🟦                     |
|-----------------------------|--------------------------------------------|---------------------------------------------|
| **ডিপ্লয়মেন্ট পদ্ধতি**     | ধীরে ধীরে পুরনো Pod কে নতুন দিয়ে replace করে | সম্পূর্ণ আলাদা নতুন environment তৈরি করে |
| **Downtime**                | সাধারণত থাকে না                             | একদমই থাকে না                              |
| **Rollback**                | তুলনামূলক ধীর — আগের ReplicaSet-এ ফিরে যেতে হয় | খুব দ্রুত — শুধু selector পরিবর্তন |
| **Testing**                 | লাইভ environment-এ                         | আলাদা environment-এ                      |
| **Complexity**              | কম                                        | কিছুটা বেশি                               |
| **Resource usage**         | কম                                        | বেশি — দুইটা deployment parallel চলে     |

---

## 🏁 Conclusion

👉 Blue-Green Deployment এমন একটা কৌশল যেটা দিয়ে downtime ছাড়াই নতুন version release করা যায়।  
👉 Testing ও rollback দুটোই অনেক সহজ হয়।  
👉 Production এ অনেক কোম্পানি এই প্যাটার্ন ব্যবহার করে নিরাপদ release এর জন্য।

---

📚 **References**  
- [Kubernetes Documentation](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/)  
- [Blue-Green Deployment Pattern](https://martinfowler.com/bliki/BlueGreenDeployment.html)
