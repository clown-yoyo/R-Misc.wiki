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


## INDEXES
Définition (maths): un index est une structure de données redondante organisée de manière à accélérer certaines recherches

```sql
CREATE CLUSTERED COLUMNSTORE INDEX idx_TrialEvent on dbo.TrialEvent
```

## PIVOT
```sql
Select ClientCode, HazardBasinName, [AIR], [RQE], [RMS], [ICM]
FROM (select ) as p
PIVOT (max(ClientLossRank) FOR SoftwareCode in ([AIR], [RQE], [RMS], [ICM])) as pvt
```

