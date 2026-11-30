TRISO 페블의 방사성 붕괴를 이용해 냉각수를 가열합니다
가동을 시작하려면 최소 {gold:{var:min_pebbles}개 페블}와 {yellow:{var:helium} {L} 헬륨}을 넣으십시오
최대 {var:max_pebbles}개보다 적은 페블을 넣으면 효율이 감소합니다
{hr}
효율이 낮을수록 전력 소모량이 증가하고 고온 냉각수 생산량은 감소합니다
{color_eu_usage:전력 소모량 ({EU/t})}{color_formula: = {var:power_usage} / 효율}
{color_hot:고온 냉각수 ({L}/t)}{color_formula: = {var:coolant_rate} * 효율}
{hr}
페블 양과 관계없이 작업 시간은 {light_purple:{var:duration}시간}입니다
작업 시작 시 저장된 {gold:페블}의 최대 {gold:{var:consumption}%}와 모든 {yellow:헬륨}을 소비합니다
작업이 끝나면 연소된 TRISO 페블을 출력합니다
가동 중 냉각수가 바닥나도 불이익은 없습니다