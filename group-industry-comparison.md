# Bang so sanh risk profile giua cac nganh

Ghi chu: Day la ban tong hop/draft de nhom co the chinh sau khi moi thanh vien share case. Rieng nganh HR / tuyen dung duoc phan tich chi tiet tu 3 case trong repo nay.

| Nganh | Harm de gap nhat | Failure mode hay lap lai | Layer hay bat dau loi | Risk profile tong the | Vi sao? |
|---|---|---|---|---|---|
| HR / tuyen dung | Opportunity loss, dignity loss, discrimination | Bias / fairness, over-reliance, escalation failure | Model, Grounding, UX | High | AI anh huong den co hoi viec lam. Sai co the khong gay hai the chat, nhung gay mat co hoi, rui ro phap ly va tac dong lon neu dung tren nhieu ung vien. |
| Giao duc / AI tutor | Misinformation, over-reliance, unequal support | Hallucination, over-reliance, harmful advice | Model, Grounding, UX | Medium-High | Sai co the lam hoc sinh hieu sai, phu thuoc qua muc vao AI, hoac nhan ho tro kem chat luong. Severity thuong thap hon y te nhung frequency cao. |
| Y te / symptom checker / health assistant | Injury, delayed intervention, harmful advice, privacy loss | Hallucination, harmful advice, escalation failure | Safety, Grounding, Model | Critical | Sai co the lam cham can thiep y te, tu dieu tri sai, bo qua trieu chung nguy hiem va lo du lieu suc khoe nhay cam. Can human escalation ro. |
| Mobility / autonomous driving | Physical injury, death, property damage | Perception failure, planning failure, escalation failure, over-reliance | Model, Safety, UX | Critical | AI dieu khien/ho tro quyet dinh trong moi truong vat ly. Severity rat cao vi co the gay tai nan va harm kho dao nguoc. |
| Media / news / social / political assistant | Misinformation, manipulation, public trust harm | Hallucination, misuse, bias, over-reliance | Grounding, Safety, Model | High | Scale rat lon; sai lech thong tin co the anh huong den niem tin cong chung, bau cu, hanh vi xa hoi. Severity tuy tung case nhung blast radius cao. |
| Content creator | Copyright harm, misinformation, reputation harm, bias | Misuse, hallucination, privacy leak, bias | Grounding, Safety, Model | Medium-High | Harm thuong lien quan den ban quyen, danh tieng, deepfake/synthetic media va thong tin sai. Scale co the cao neu noi dung viral. |

## Cau hoi thao luan

| Cau hoi | Nganh co kha nang cao nhat | Ly do ngan |
|---|---|---|
| Nganh nao co Severity tiem nang cao nhat? | Y te va Mobility | Sai co the gay hai the chat, cham can thiep, tai nan hoac tu vong. |
| Nganh nao co Scale tiem nang lon nhat? | Media / news / social / political assistant | Mot noi dung sai hoac thao tung co the lan den hang trieu nguoi. |
| Nganh nao co Probability/Frequency cao nhat? | Giao duc, HR, Content creator | Cac he thong nay duoc dung lap lai hang ngay voi nhieu user/task. |
| Nganh nao xu ly du lieu nhay cam ro nhat? | Y te va HR | Y te co du lieu suc khoe; HR co du lieu danh tinh, viec lam, tuoi, disability, video/interview. |
| Nganh nao can human-in-the-loop ro nhat? | Y te, Mobility, HR | Can escalation khi co rui ro injury, tai nan, hoac mat co hoi viec lam. |
| Nganh nao can bar "duoc ship" cao nhat? | Y te va Mobility | Hau qua sai kho dao nguoc va co the anh huong den tinh mang. |

