Для отримання даних для роботи з проектом я буду використовувати Fantasy Basketball API, яка повертає дані у форматі XML. За допомогою цього API можна отримати інформацію про гравців, а також про їх травми.

Для того щоб отримати інформацію про гравців, потрібно використати https://www.fantasybasketballnerd.com/service/players, де можна отримати такі дані:
* playerId;
* name;
* team;
* position;
* height;
* weight;
* dob;
* school;

Для того щоб отримати інформацію про травми гравців потрібно використати https://www.fantasybasketballnerd.com/service/injuries, де можна отримати такі дані:
* playerId;
* name;
* injury;
* notes;
* updated;

Також я буду використовувати бібліотеку nba_api, для того щоб отримати статистику гравців. За посиланням https://stats.nba.com/stats/playercareerstats можна отримати доступ до таких датасетів як:
* CareerTotalsAllStarSeason;
* CareerTotalsCollegeSeason;
* CareerTotalsPostSeason;
* CareerTotalsRegularSeason;
* SeasonRankingsPostSeason;
* SeasonRankingsRegularSeason;
* SeasonTotalsAllStarSeason;
* SeasonTotalsCollegeSeason;
* SeasonTotalsPostSeason;
* SeasonTotalsRegularSeason.