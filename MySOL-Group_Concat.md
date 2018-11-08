group_concat(concat('{keyword:"',a.keyword, '",cnt:"', a.cnt, '"}')) as mecodata



select result.month as date, 
		group_concat(concat('{keyword:"',result.keyword, '",cnt:"', result.cnt, '"}')) as mecodata
        from
		(
			select /* /tt2/demo/demo/ong_meco_retrieveKeywordBuzzCounts */
				b.keyword ,
				count(1) as cnt,
            	substring(crawled_date,6,2) as month
			from trendtracker.t_lem_keyword a
				inner join trendtracker.t_tp_result_rank_batch b
					on a.code_id in ('lem_01_01_04')  
					and a.keyword = b.keyword
					and b.crawled_date >= '2018-03-01' AND b.crawled_date < '2018-07-01' + INTERVAL 1 DAY
			group by month, b.keyword
			order by month ASC, b.keyword
			) result;