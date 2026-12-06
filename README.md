# Автор: Череватюк
# Що робить код: рахує замовлення за тиждень і малює стовпчикову діаграму
# Дані умовні

days <- c(«Mon», «Tue», «Wed», «Thu», «Fri», «Sat», «Sun»)
orders <- c(12, 15, 9, 20, 18, 25, 14)

total <- sum(orders)
best_day <- days[which.max(orders)]

cat(«Total orders:», total, «\n»)
cat(«Best day:», best_day, «\n»)

barplot(orders, names.arg = days, main = «Orders per week», ylab = «Orders»)# r-test-repo
