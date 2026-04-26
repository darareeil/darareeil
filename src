import React, { useState, useCallback, useMemo } from 'react';
import { AnimatePresence, motion } from 'framer-motion';
import {
  createInitialBoard,
  getValidDestinations,
  getMovablePieces,
  executeMove,
  checkWinner,
  belongsTo,
  isKing,
  isWhite,
  EMPTY,
} from '@/lib/gameLogic';

function Chip({ piece, isSelected, isMovable }) {
  const white = isWhite(piece);
  const king = isKing(piece);
  return (
    <motion.div
      initial={{ scale: 0 }}
      animate={{ scale: 1 }}
      exit={{ scale: 0 }}
      transition={{ type: 'spring', stiffness: 500, damping: 30 }}
      className={`
        w-[78%] h-[78%] rounded-full flex items-center justify-center relative
        ${white
          ? 'bg-gradient-to-br from-emerald-300 to-emerald-600 border-2 border-emerald-200/60'
          : 'bg-gradient-to-br from-amber-300 to-amber-600 border-2 border-amber-200/60'
        }
        ${isSelected ? 'ring-2 ring-white ring-offset-1 ring-offset-transparent shadow-[0_0_14px_rgba(255,255,255,0.35)]' : ''}
        ${isMovable && !isSelected ? 'ring-2 ring-red-500 ring-offset-1 ring-offset-transparent animate-pulse shadow-[0_0_10px_rgba(239,68,68,0.8)]' : ''}
      `}
    >
      <div className={`w-[55%] h-[55%] rounded-full border ${white ? 'border-emerald-200/40 bg-emerald-400/30' : 'border-amber-200/40 bg-amber-400/30'} flex items-center justify-center`}>
        {king && <span className="text-[10px] font-bold text-white/90 select-none">K</span>}
      </div>
    </motion.div>
  );
}

export default function Game() {
  const [board, setBoard] = useState(createInitialBoard);
  const [currentPlayer, setCurrentPlayer] = useState(1);
  const [selectedPiece, setSelectedPiece] = useState(null);
  const [validDests, setValidDests] = useState([]);
  const [multiCapture, setMultiCapture] = useState(null);
  const [winner, setWinner] = useState(null);

  const movablePieces = useMemo(() => {
    if (winner) return new Set();
    if (multiCapture) return new Set([`${multiCapture.row},${multiCapture.col}`]);
    return getMovablePieces(board, currentPlayer);
  }, [board, currentPlayer, multiCapture, winner]);

  const validDestSet = useMemo(() => new Set(validDests.map(d => `${d.to[0]},${d.to[1]}`)), [validDests]);

  const endTurn = useCallback((newBoard, nextPlayer) => {
    setMultiCapture(null);
    setSelectedPiece(null);
    setValidDests([]);
    setCurrentPlayer(nextPlayer);
    const w = checkWinner(newBoard, nextPlayer);
    if (w) setWinner(w);
  }, []);

  const handleCellClick = useCallback((row, col) => {
    if (winner) return;
    const piece = board[row][col];

    if (multiCapture) {
      const dest = validDests.find(d => d.to[0] === row && d.to[1] === col);
      if (dest) {
        const newBoard = executeMove(board, [multiCapture.row, multiCapture.col], dest.to, dest.captured);
        setBoard(newBoard);
        const nextDests = getValidDestinations(newBoard, currentPlayer, dest.to[0], dest.to[1]);
        if (nextDests.length > 0 && nextDests[0].isCapture) {
          setMultiCapture({ row: dest.to[0], col: dest.to[1] });
          setSelectedPiece([dest.to[0], dest.to[1]]);
          setValidDests(nextDests);
        } else {
          endTurn(newBoard, currentPlayer === 1 ? 2 : 1);
        }
      }
      return;
    }

    if (belongsTo(piece, currentPlayer) && movablePieces.has(`${row},${col}`)) {
      setSelectedPiece([row, col]);
      setValidDests(getValidDestinations(board, currentPlayer, row, col));
      return;
    }

    if (selectedPiece) {
      const dest = validDests.find(d => d.to[0] === row && d.to[1] === col);
      if (dest) {
        const newBoard = executeMove(board, selectedPiece, dest.to, dest.captured);
        setBoard(newBoard);
        const nextDests = getValidDestinations(newBoard, currentPlayer, dest.to[0], dest.to[1]);
        if (dest.isCapture && nextDests.length > 0 && nextDests[0].isCapture) {
          setMultiCapture({ row: dest.to[0], col: dest.to[1] });
          setSelectedPiece([dest.to[0], dest.to[1]]);
          setValidDests(nextDests);
        } else {
          endTurn(newBoard, currentPlayer === 1 ? 2 : 1);
        }
      } else {
        setSelectedPiece(null);
        setValidDests([]);
      }
    }
  }, [board, currentPlayer, selectedPiece, validDests, movablePieces, multiCapture, winner, endTurn]);

  const resetGame = useCallback(() => {
    setBoard(createInitialBoard());
    setCurrentPlayer(1);
    setSelectedPiece(null);
    setValidDests([]);
    setMultiCapture(null);
    setWinner(null);
  }, []);

  return (
    <div className="fixed inset-0 bg-background flex flex-col items-center justify-center select-none">
      {/* Board — fills available width, square */}
      <div className="w-[min(100vw,100vh)] aspect-square max-w-[480px] max-h-[480px] border border-border/50 rounded-lg overflow-hidden shadow-2xl">
        <div className="grid grid-cols-8 grid-rows-8 w-full h-full">
          {board.map((row, r) =>
            row.map((piece, c) => {
              const isDark = (r + c) % 2 === 1;
              const isSelected = selectedPiece && selectedPiece[0] === r && selectedPiece[1] === c;
              const isValidDest = validDestSet.has(`${r},${c}`);
              const isMovable = movablePieces.has(`${r},${c}`);

              return (
                <div
                  key={`${r}-${c}`}
                  onClick={() => handleCellClick(r, c)}
                  className={`
                    relative flex items-center justify-center overflow-hidden
                    ${isDark ? 'bg-gray-800' : 'bg-white'}
                    ${isSelected ? 'bg-primary/20' : ''}
                    active:opacity-80
                  `}
                >
                  {/* Valid move dot */}
                  {isValidDest && piece === EMPTY && (
                    <motion.div
                      initial={{ scale: 0 }}
                      animate={{ scale: 1 }}
                      className="w-[28%] h-[28%] rounded-full bg-primary/50 border border-primary/70"
                    />
                  )}

                  {/* Capture ring */}
                  {isValidDest && piece !== EMPTY && (
                    <motion.div
                      initial={{ scale: 0.8 }}
                      animate={{ scale: 1 }}
                      className="absolute inset-[8%] rounded-full border-2 border-destructive/70 pointer-events-none"
                    />
                  )}

                  {/* Chip */}
                  <AnimatePresence mode="popLayout">
                    {piece !== EMPTY && (
                      <div key={`${r}-${c}-${piece}`} className="absolute inset-0 flex items-center justify-center">
                        <Chip piece={piece} isSelected={isSelected} isMovable={isMovable} />
                      </div>
                    )}
                  </AnimatePresence>
                </div>
              );
            })
          )}
        </div>
      </div>


    </div>
  );
}
