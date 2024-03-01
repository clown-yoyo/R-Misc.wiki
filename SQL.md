## Stored proc

## de-activate indexes 
```sql
ALTER INDEX idx_BlendRank ON dbo.BlendRank DISABLE
ALTER INDEX idx_BlendRank on dbo.BlendRank REBUILD
end
```

to review:
```sql
select * from sys.indexes where name like '%idx%_BlendLoss%' order by name
```

## Intellisense
by using Edit -> Intellisense -> Refresh Local Cache

## Index Views
Require WITH SCHEMABINDING and dbo. before table names