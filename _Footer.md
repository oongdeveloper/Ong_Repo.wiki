**MyBatis**

`<statement name="retrieveKeywordBuzzCounts">`
		`select /* /tt2/category/socialCategory/retrieveKeywordBuzzCounts */`
			`if(@temp=inc, @rank:=@rank, @rank:=@rank+1) AS rank,`
			`a.keyword,`
			`a.cnt,`
			`@temp:=inc as inc`
		`from (`
				`select`
					`a.keyword,`
					`a.cnt,`
					`a.cnt - ifnull(b.cnt, 0) as inc`
				`from (`
					`select`
						`b.keyword,`
						`count(1) cnt`
					`from trendtracker.t_lem_keyword a`
						`inner join trendtracker.t_tp_result_rank_batch b`
						`on {#1}`
							`and a.keyword = b.keyword`
							`and b.crawled_date &gt;= ${fromDate} AND b.crawled_date &lt; ${toDate} + INTERVAL 1 DAY`
					`group by b.keyword`
				`) a`
				`left outer join (`
					`select`
						`b.keyword,`
						`count(1) cnt`
					`from trendtracker.t_lem_keyword a`
						`inner join trendtracker.t_tp_result_rank_batch b`
						`on {#1}`
							`and a.keyword = b.keyword`
							`and b.crawled_date &gt;= ${pFromDate} AND b.crawled_date &lt; ${pToDate} + INTERVAL 1 DAY`
					`group by b.keyword`
				`) b`
				`on a.keyword = b.keyword`
				`{#2}`
				`limit 99999`
			`) a,`
			`(select @rank:=0, @temp:=0) r`
		`<append condition="${codes}.NOTEMPTY" id="#1" iterate="${codes}" startswith="a.code_id in (" endswith=")" conjunction=",">`
			`${codes}`
		`</append>`
        `<append condition="${order}.EQ.keyword" id="#2">`
            `order by keyword`
        `</append>`
        `<append condition="${order}.EQ.inc" id="#2">`
            `order by inc desc, cnt desc`
        `</append>`
        `<append condition="${order}.EQ.cnt" id="#2">`
            `order by cnt desc, inc desc`
        `</append>`
	`</statement>`