 iptables -A OUTPUT -d 9.134.199.17 -p TCP --dport 9004 -j REJECT

iptables -L -n  --line-number  #查询策略并显示编号

iptables -D INPUT x   # x 为查询到的策略编号