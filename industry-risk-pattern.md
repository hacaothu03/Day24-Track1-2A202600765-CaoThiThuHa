# Tong hop pattern rui ro cua nganh HR / tuyen dung

## Pattern chinh

Qua 3 case Amazon, iTutorGroup va Workday/Mobley, pattern rui ro lon nhat cua AI trong HR / tuyen dung la **bias/fairness dan den opportunity loss**.

AI trong tuyen dung thuong duoc dua vao o buoc dau cua funnel: loc CV, cham diem ung vien, xep hang, dat knockout rule, hoac danh gia video interview. Day la vi tri rat nguy hiem vi neu ung vien bi loai som, ho co the khong bao gio gap duoc human reviewer. Harm khong phai luc nao cung nhin thay ngay, nhung co the anh huong den thu nhap, su nghiep, danh du va cam giac duoc doi xu cong bang.

## Rui ro lap lai qua cac case

| Pattern | Case minh hoa | Giai thich |
|---|---|---|
| Historical bias tro thanh model bias | Amazon | Model hoc tu du lieu tuyen dung cu, trong do nhom nam chiem uu the trong nganh cong nghe, nen co xu huong uu tien profile giong qua khu. |
| Rule tu dong tao discrimination truc tiep | iTutorGroup | Phan mem tu dong reject ung vien theo nguong tuoi/gioi tinh. Day la failure ro nhat, gan voi legal exposure. |
| Proxy bias va opacity | Workday/Mobley | Ke ca khi model khong dung truc tiep protected traits, cac feature nhu career gap, employment history, keyword, score match co the tro thanh proxy. |
| Thieu appeal/human review | Ca 3 case | Ung vien bi reject som thuong khong co ly do cu the, kho sua du lieu, kho khieu nai va kho biet AI co lien quan hay khong. |
| Vendor accountability gap | Workday/Mobley, Hire-tech noi chung | Employer noi vendor cung cap tool; vendor noi employer moi ra quyet dinh cuoi. Khoang trong trach nhiem lam risk kho kiem soat. |

## Risk profile cua HR / tuyen dung

Risk profile tong the: **High**.

Ly do:

- **Severity: High** vi mat co hoi viec lam co the anh huong den thu nhap, career path, dignity va quyen duoc doi xu cong bang.
- **Scale: High** vi mot cong cu HR co the duoc dung boi nhieu cong ty va xu ly so luong lon ung vien.
- **Probability: Medium-High** vi du lieu lich su tuyen dung thuong da co bias va hiring workflow co nhieu proxy nhay cam.
- **Frequency: High** vi screening la tac vu lap lai lien tuc trong moi dot tuyen.

## Neu la team san pham, nen sua gi truoc?

1. Khong cho phep reject tu dong dua tren protected traits hoac proxy nhay cam neu chua co audit.
2. Bat buoc co human review voi reject o high-stakes step, dac biet khi score thap bat thuong.
3. Audit disparate impact theo gioi, tuoi, race/ethnicity, disability neu phap luat cho phep va co co che bao ve privacy.
4. Giai thich ly do reject o muc co ich cho ung vien, khong chi gui email chung chung.
5. Tao kenh appeal/escalation cho ung vien.
6. Luu log model/rule/version de dieu tra khi co khieu nai.
7. Kiem tra vendor: data training, evaluation, bias testing, documentation, model card, audit report va trach nhiem phap ly.

