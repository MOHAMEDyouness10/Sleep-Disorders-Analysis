# Sleep-Disorders-Analysis
# Start coding here
# Use as many cells as you need
import pandas as pd
import matplotlib.pyplot as plt 
data=pd.read_csv("sleep_health_data.csv")
df=pd.DataFrame(data)
df.head(20)
sleep_duration=df.groupby("Occupation")["Sleep Duration"].mean()
lowest_sleep_occ=sleep_duration.sort_values().index[0]
print(lowest_sleep_occ)
lowest_sleep_quality_occ=df.groupby("Occupation")["Quality of Sleep"].mean().sort_values().index[0]
print(lowest_sleep_quality_occ)
if lowest_sleep_occ==lowest_sleep_quality_occ:
    same_occ=True
else:
    same_occ=False
    normal=df[(df["BMI Category"]=="Normal") & (df["Sleep Disorder"]=="Insomnia")]
length=len(df[df["BMI Category"]=="Normal"])
normal_insomnia_ratio=round(len(normal)/length,2)
Overweight=df[(df["BMI Category"]=="Overweight")&(df["Sleep Disorder"]=="Insomnia")]
length2=len(df[df["BMI Category"]=="Overweight"])
Overweight_insomnia_ratio=round(len(Overweight)/length2,2)
Obese=df[(df["BMI Category"]=="Obese") & (df["Sleep Disorder"]=="Insomnia")]
length3=len(df[df["BMI Category"]=="Obese"])
Obese_insomnia_ratio= round(len(Obese)/length3 , 2)
bmi_insomnia_ratios={
    "Normal":normal_insomnia_ratio,
    "Overweight":Overweight_insomnia_ratio,
    "Obese":Obese_insomnia_ratio
}
