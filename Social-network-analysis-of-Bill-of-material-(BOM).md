# การสร้าง Graph Algorithm ด้วย Neo4j on Desktop
### Download here:: https://neo4j.com/download/
### Getting Started with Neo4j Desktop:: https://neo4j.com/videos/getting-started-with-neo4j-desktop-1-2-7-on-windows/

### การสำรวจข้อมูลและนำข้อมูลเข้าไปใช้งาน ประกอบด้วยชุดข้อมูล 1 ชุดโดยแยกเป็น Node และ Edge ในการสร้าง Graph Algorithm โดยนำเข้าจาก CSV file ดังนี้
ส่วนของ Node ประกอบด้วย

- ชุดข้อมูลของ Item ที่ประกอบด้วย Item ที่เป็น Finish good, Raw Material, และมีรายระเอียดของสินค้าเก็บเป็น Attribute

`load csv with headers from “file:///Item.csv” as items`
`merge(n1:Item{ItemNo:items.ItemNo,Description:items.Description,uom:items.UOM,UnitCost:items.UnitCost,UnitPrice:items.UnitPrice})`
`return n1`


- ชุดข้อมูลของ Product BOM (สูดรการผลิต), มีรายละเอียดเก็บเป็น Attribute

`load csv with headers from “file:///ProductionBOM.csv” as prodBOM`
`merge(n2:Production{ProductionBOMNo:prodBOM.ProductionBOM,Description:prodBOM.ProductionBOMDescripion ,UOM:prodBOM.UOM})`
`return n2`

- ชุดข้อมูลของ Vendor ที่เป็นผู้ขายสินค้าประเภท Raw Material ให้ในการใช้ผลิต

`load csv with headers from “file:///Vendor.csv” as Vendor`
`merge(n3:Vendor{VendorNo:Vendor.VendorNo,Name:Vendor.Name})`
`return n3`

- ชุดข้อมูลของรายได้สะสมของแต่ละ Item โดยจะนำไปวิเคราะห์ต้นทุนต่อไป

`load csv with headers from “file:///Revenue.csv” as Rev`
`merge(n4:Revenue{RevenueNo:Rev.Revenue,RevItemNo:Rev.ItemNo,RevAmount:Rev.RevenueAmount,Profit:Rev.Profit})`
`return n4`

- ชุดข้อมูลของราคาซื้อ ของ Item ที่เป็น Raw Material โดยมีข้อมูลของ Vendor เป็น Attribute

`load csv with headers from “file:///PurPrice.csv” as PurchP`
`merge(n5:PurchPrice{PurchPriceNo:PurchP.PurPrice,VendorP:PurchP.VendorPP,ItemP:PurchP.ItemPP})`
`return n5`

ส่วนของ Edge ประกอบด้วย
- ความสัมพันธ์ระหว่าง Item กับ Production BOM คือ Item นี้ใช้สูตรการผลิตอะไร เป็น Directed Graph

`load csv with headers from “file:///Item_BOM.csv” as ItemBOM`
`MERGE (source1:Item{ItemNo:ItemBOM.From})`
`MERGE(target1:Production{ProductionBOMNo:ItemBOM.To})`
`MERGE (source1)-[:PRODUCTIONBOM]->(target1)`
`return source1,target1`

- ความสัมพันธ์ระหว่าง Production BOM กับ Item คือ สูตรการผลิตนี้ประกอบด้วย Item อะไรบ้าง โดยมี weight เป็นQtyperUnit เป็น Bipartite graph

`load csv with headers from “file:///ProductionBOM_HaveItem.csv” as ProdBOMItem`
`MERGE (source2:Production{ProductionBOMNo:ProdBOMItem.From})`
`MERGE(target2:Item {ItemNo:ProdBOMItem.To})`
`MERGE (source2)-[:HAVE {QtyperUnit:ProdBOMItem.Qty}]->(target2)`
`return source2,target2`

- ความสัมพันธ์ระหว่าง Item และ Purch Price คือบอกว่ามี Item นี้มีราคาซื้ออะไรบ้างโดยมี Vendor เป็น Directed Graph

`load csv with headers from “file:///Item_PurchPrice.csv” as ItemPurchP`
`MERGE(source3:Item{ItemNo:ItemPurchP.From})`
`MERGE(target3:PurchPrice{PurchPriceNo:ItemPurchP.To})`
`MERGE (source3)-[:HaveUnitCost {PurchPrice:ItemPurchP.PurchPrice}]->(target3)`
`return source3,target3`

- ความสัมพันธ์ระหว่าง Vendor และ Item คือ Vendor แต่ละรายขาย Item ที่เป็น Raw Material อะไรบ้าง โดยมี weight เป็น Unit Price เป็น Directed Graph

`load csv with headers from “file:///Vendor_PurchPrice.csv” as VPurchP`
`MERGE(source4:Vendor{VendorNo:VPurchP.FROM})`
`MERGE(target4:PurchPrice{PurchPriceNo: VPurchP.To})`
`MERGE (source4)-[:HavePrice]->(target4)`
`return source4,target4`

### การเรียกดูข้อมูลยอดขายที่มากที่สุด 5 ลำดับ
เพื่อนำมาวิเคราะห์ต้นทุน และกำไรที่ได้ จากการเรียกดู พบว่าสินค้าที่ขายดีที่สุดคือ สินค้ารหัส FG1000 ซึ่งเมื่อเทียบกับ Ratio ของกำไรแล้วเป็นสัดส่วนที่ดี แต่ในการครั้งนี้เพื่อตอบปัญหาต้นทุนสูงกำไรต่ำ จึกมาพิจารณาในอันดับอื่นๆ คือ สินค้าลำดับที่ 3 FG1010 ยอดขายสูงแต่เมื่อเทียบกับ Ratio ขอกำไรแล้วเป็นสัดส่วนที่น้อยมา เราจึงต้องการวิเคราะห์ว่าเกิดจากสาเหตุอะไร โดยสมมติฐานข้างต้นคือ อาจมีต้นทุนการผลิตที่สูงเกินไป

`merge (r:Revenue)`
`return r.RevenueNo,r.RevItemNo,`
`round(apoc.convert.toFloat(r.RevAmount),2) as Revenue,`
`round(apoc.convert.toFloat(r.Profit),2) as Profit, round(apoc.convert.toFloat(r.Profit)/apoc.convert.toFloat(r.RevAmount)*100,2) as ProfitRatio`
`order by apoc.convert.toFloat(r.RevAmount) desc limit 5`

### การหาต้นทุนของสินค้ารหัส FG1010 เพื่อมาวิเคราะห์ต้นทุนสูงกำไรต่ำ 
โดยกำหนดให้ FG1010 มี status ของสินค้า ว่าเป็น TopSalesLossProfit และทำการเรียกดูข้อมูลของสินค้า จะเห็นได้ว่า กราฟจะแสดง รายละเอียดของสินค้า ว่าสินค้านี้ใช้ Production BOM อะไร แล้วใน Production BOM นั้นประกอบด้วย Raw material หรือ Finish Goods อะไรบ้าง ซึ่งในแต่ละNode นั้นมี Unit Cost ณ ปัจจุบันอยู่ และในความสัมพันธ์ของแต่ละ Node จะ มีค่า Weight ที่บ่งบอกถึงปริมาณที่ใช้ (QtyPerUnit) ทำให้สามารถคำนวณหาต้นทุนของสินค้านี้ได้

#CodeFindTopSalesLossProfit

`merge (r:Revenue)`
`return r.RevenueNo,r.RevItemNo,`
`round(apoc.convert.toFloat(r.RevAmount),2) as Revenue,`
`round(apoc.convert.toFloat(r.Profit),2) as Profit, round(apoc.convert.toFloat(r.Profit)/apoc.convert.toFloat(r.RevAmount)*100,2) as ProfitRatio`
`order by`
`apoc.convert.toFloat(r.Profit)/apoc.convert.toFloat(r.RevAmount)*100,`
`apoc.convert.toFloat(r.RevAmount) desc limit 1;`

#CodeCreateRelationLossProfit

`MERGE(n5:LossProfit{Meaning:’TopSaleLossProfit’,TItemNo:’.FG1010'})`
`MERGE(i:Item{ItemNo:’FG1010'})`
`MERGE (n5)-[:LossProfit]->(i)`
`Return n5,i`

#CodeExpainBOMofLossProfit

`merge (l:LossProfit{Meaning:’TopSaleLossProfit’})-[:LossProfit]->(i:Item)-[pb:PRODUCTIONBOM]->(p:Production)-[h:HAVE]->(b:Item)-[pb2:PRODUCTIONBOM]->(p2:Production)-[h2:HAVE]->(b2:Item)`
`RETURN DISTINCT l,i,p,b,p2,b2`

### การคำนวณต้นทุนนั้นจะสามารถแจกแจงได้เป็นแต่ละสินค้า
โดยมีการคิดยอด CoustAmount ให้ในสินค้าแต่ละรายการเพื่อให้เห็นรายละเอียดของสินค้านั้นด้วย จะได้ผลดังนี้

`merge (l:LossProfit{Meaning:’TopSaleLossProfit’})-[:LossProfit]->(i:Item)-[pb:PRODUCTIONBOM]->(p:Production)-[h:HAVE]->(b)`
`RETURN i.ItemNo,i.Description,p.ProductionBOMNo,b.ItemNo,h.QtyperUnit as QuantityPerUnit,b.UnitCost as UnitCost,`
`(apoc.convert.toFloat(h.QtyperUnit)*apoc.convert.toFloat(b.UnitCost)) as CostAmount`

### การลดต้นทุนสินค้าของส่วนประกอบด้วย Dijkstra’s Algorithm 
คือหาระยะทางที่สั้นที่สุด(UnitCost) จาก Vendor ที่มี contact อยู่แล้วจะเห็นได้ว่าระบบจะแสดงต้นทุนที่เป็นไปได้ออกมาโดยระบุว่า Vendor รายไหนที่ขายด้วยราคาที่ต่ำนี้อยู่

`MATCH (c1:Item{ItemNo:’RM1001'})`
`MATCH (c2:PurchPrice{ItemP:’RM1001'})`
`CALL apoc.algo.dijkstra(c1,c2,’HaveUnitCost’,’PurchPrice’) YIELD path,weight RETUEN c2.VenderP as VendorNo,apoc.convert.tofloat(weight) as MinimumPurchPrice`
`ORDER by apoc.convert.tofloat(weight) limit 1`


### การลดต้นทุนสินค้าของส่วนประกอบด้วยการสร้างProduction BOM ตัวใหม่ โดยนำ Raw Material ที่มีต้นทุนไม่สูงมากมาประกอบกันแต่ยังต้องคำนึงถึงคุณภาพ


