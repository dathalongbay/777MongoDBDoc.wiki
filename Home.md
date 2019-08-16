### Tài liệu mongo
###  https://docs.mongodb.com/
### Tìm kiếm theo 1 field trong collection
###  db.getCollection('products').find({_id:15098})
### Tìm kiếm theo nhiều field trong collection
###  db.getCollection('products').find({retailer_id:211,status:3,total_count:0})
### Update lại report
### db.getCollection('ProductOrderCrossChecking').find({retailer_id:848}).sort({_id:-1})
### https://docs.mongodb.com/manual/reference/operator/query/all/
